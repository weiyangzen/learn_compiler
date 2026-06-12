# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_struct_ops_module.c

## Purpose
This serial struct_ops test validates module-defined struct_ops behavior, map BTF metadata, nullable/forgotten callbacks, incompatible signatures, detach notification, and unsupported-ops suites.

## Important APIs/data structures
It uses skeletons `struct_ops_module`, `struct_ops_nulled_out_cb`, `struct_ops_forgotten_cb`, `struct_ops_detach`, and `unsupported_ops`. Helpers include `check_map_info()` for `bpf_map_info`/`bpf_btf_info`, `attach_ops_and_check()` for struct_ops attachment and BSS result checks, and epoll state for link detach notification.

## Control flow
`serial_test_struct_ops_module()` runs six named subtests and `RUN_TESTS(unsupported_ops)`. Load tests mutate skeleton struct_ops values before load, attach maps, and verify BSS callback results. Negative tests assert libbpf load rejection for nonzero unsupported fields or forgotten callbacks and capture log text. The detach test attaches a struct_ops map, registers the link fd with epoll, detaches it, and waits for `EPOLLHUP`.

## Dependencies
Dependencies include `bpf_testmod` module BTF, struct_ops module support, epoll, libbpf log capture helpers, and generated skeletons.

## Integration points
The file integrates libbpf struct_ops map creation, kernel module BTF identity, callback invocation during module registration, and BPF link lifecycle semantics.

## Risks
It is serial because module/global struct_ops state can conflict with parallel tests. Expected log substring checks are brittle to libbpf wording changes.

## Test/build signals
Pass requires correct BTF object name `bpf_testmod`, expected callback return BSS values, intended load accept/reject outcomes, and a single epoll hangup after link detach.
