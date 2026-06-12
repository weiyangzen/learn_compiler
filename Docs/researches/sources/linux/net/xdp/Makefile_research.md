# Research: sources/linux/net/xdp/Makefile

## Purpose

`Makefile` defines the object composition for AF_XDP sockets, UMEM, rings, XSKMAP, buffer pools, and optional diagnostics.

## Important APIs/Data Structures

- `obj-$(CONFIG_XDP_SOCKETS)` includes `xsk.o`, `xdp_umem.o`, `xsk_queue.o`, `xskmap.o`, and `xsk_buff_pool.o`.
- `obj-$(CONFIG_XDP_SOCKETS_DIAG)` includes `xsk_diag.o`.

## Control Flow

Kbuild compiles the selected objects into the networking build. `xsk.o` contains the PF_XDP socket family `fs_initcall`; `xsk_diag.o` has independent module init/exit for SOCK_DIAG registration.

## Dependencies

The file depends on Kconfig symbols from `net/xdp/Kconfig`. The implementation objects mutually depend on internal headers `xsk.h`, `xsk_queue.h`, and `xdp_umem.h`.

## Integration Points

The object list wires together socket lifecycle, UMEM pinning, ring allocation, XDP buffer pool management, BPF XSKMAP support, and diagnostics. Driver-facing exported symbols come from `xsk.c` and `xsk_buff_pool.c`.

## Risks

The AF_XDP implementation is split across tightly coupled objects; omitting one mandatory object would cause unresolved symbols or incomplete runtime behavior. Diagnostic support is optional and must not be assumed by base socket code.

## Test/Build Signals

Build signals include clean links for base AF_XDP and optional diag module configurations. Runtime smoke tests are PF_XDP socket creation, XSKMAP creation/update, UMEM registration, and optional diag registration.
