# Research: sources/linux/io_uring/Kconfig

## Purpose
This Kconfig fragment declares optional io_uring feature toggles for zero-copy receive and BPF integration.

## Important APIs/Data Structures
It defines `CONFIG_IO_URING_ZCRX`, `CONFIG_IO_URING_BPF`, and `CONFIG_IO_URING_BPF_OPS` as `def_bool y` options gated by dependencies. These symbols control compilation of corresponding source files in the io_uring Makefile.

## Control Flow
There is no runtime control flow. Kconfig resolves dependencies during configuration; enabled symbols then drive object selection at build time.

## Dependencies
`IO_URING_ZCRX` depends on `IO_URING`, `PAGE_POOL`, `INET`, and `NET_RX_BUSY_POLL`. `IO_URING_BPF` depends on `BPF` and `NET`. `IO_URING_BPF_OPS` depends on `IO_URING`, `BPF_SYSCALL`, `BPF_JIT`, and `DEBUG_INFO_BTF`.

## Integration Points
The Makefile uses these symbols to include `zcrx.o`, `bpf_filter.o`, and `bpf-ops.o`. Header stubs such as `bpf_filter.h` and `bpf-ops.h` also use these symbols to provide real or no-op interfaces.

## Risks
Because these are default-on when dependencies are met, new dependency mistakes can silently expand io_uring's build surface. BPF ops require BTF and JIT support; enabling without correct verifier/kfunc support would fail build or runtime registration.

## Test/Build Signals
Configuration output and object inclusion are the primary signals. Builds with and without BPF, networking, busy-poll, and BTF dependencies should select the expected objects and compile corresponding header stubs.
