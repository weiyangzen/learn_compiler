# Research: sources/linux/tools/hv/hv_get_dns_info.sh

## Purpose

`hv_get_dns_info.sh` is a distro-example helper used by the KVP daemon to return configured DNS server addresses.

## Important APIs and Data Structures

- It reads `/etc/resolv.conf`.
- It prints the second field of lines beginning with `nameserver`.
- All parsing is handled by a single `awk` command.

## Control Flow

The script `exec`s awk, replacing the shell process. Awk scans resolv.conf and emits each nameserver address on its own line while suppressing stderr.

## Dependencies

It depends on `/bin/sh`, awk, and a resolv.conf format compatible with `nameserver <address>` lines.

## Integration Points

`hv_kvp_daemon` invokes the installed helper to keep DNS discovery distro-specific and external to the daemon.

## Risks

It ignores resolver sources outside `/etc/resolv.conf`, such as systemd-resolved state or NetworkManager APIs. Lines with leading whitespace before `nameserver` are not matched.

## Test and Build Signals

There is no build step. Runtime validation is stdout containing the configured resolver IPs, one per line, for simple resolv.conf files.
