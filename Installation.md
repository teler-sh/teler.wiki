### Binary

The installation is easy. You can download a prebuilt binary from [releases page](https://github.com/kitabisa/teler/releases), unpack and run! or run with:

```bash
▶ curl -sSfL 'https://ktbs.dev/get-teler.sh' | sh -s -- -b /usr/local/bin
```

### Docker

Pull the Docker image by running:

```bash
▶ docker pull kitabisa/teler
```

### Source

Using [Go _(v1.14+)_](https://golang.org/doc/install) compiler:

```bash
▶ GO111MODULE=on go get -u ktbs.dev/teler/cmd/teler
```

<table>
  <td><b>NOTE:</b> The same command above also works for update to the latest version.</td>
</table>

### — or

Manual building executable from source code:

```bash
▶ git clone https://github.com/kitabisa/teler
▶ cd teler
▶ make build
▶ (sudo) mv ./bin/teler /usr/local/bin
```