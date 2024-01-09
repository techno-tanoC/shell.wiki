## Docker
### ファイルのowner
`userns-remap` で解決できるかも

`/etc/subuid` & `/etc/subgid`

```
techno:1000:1 ←この行を追加
techno:100000:65536
```

`/etc/docker/daemon.json` 

```json
{
  "userns-remap": "default"
}
```

docker daemonを再起動

- Docker Desktop for Macの場合はデフォルトで良い感じにrootとホスト側が対応する
- Dockerのrooless modeを使う方法もあるが、現状rootless modeの制約が面倒かも

参考
- [Isolate containers with a user namespace | Docker Docs](https://docs.docker.com/engine/security/userns-remap/)
- [remap docker user to host user.](https://gist.github.com/heyfluke/b8372df866ec2584f9a51ca7d7fe9ebb)
