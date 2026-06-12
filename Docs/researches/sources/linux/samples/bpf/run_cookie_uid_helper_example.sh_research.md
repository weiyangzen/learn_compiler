# Research: sources/linux/samples/bpf/run_cookie_uid_helper_example.sh

## Purpose
Mounts a temporary bpffs, runs the per-socket stats sample with a pinned BPF program path, and cleans up iptables and mount state on exit.

## Important APIs/Data Structures
Defines `local_dir`, `root_dir`, `mnt_dir`, and `on_exit` trap function.

## Control Flow
The script creates a temporary directory, installs an EXIT trap, mounts bpffs there, runs `./per_socket_stats_example ${mnt_dir}/bpf_prog $1`, and on exit deletes the iptables rule, unmounts, and removes the directory.

## Dependencies
Depends on bash, mount privileges, iptables, bpffs, and the `per_socket_stats_example` binary.

## Integration Points
Wrapper for `cookie_uid_helper_example.c`, which pins a program and adds the iptables rule.

## Risks
Cleanup always attempts to delete the iptables rule even if insertion failed or option differs. Only one user option is forwarded. `root_dir` is unused.

## Test/Build Signals
Successful execution mounts bpffs temporarily and the C sample prints traffic/cookie stats. After exit, the temp mount directory should be gone and the iptables rule removed.
