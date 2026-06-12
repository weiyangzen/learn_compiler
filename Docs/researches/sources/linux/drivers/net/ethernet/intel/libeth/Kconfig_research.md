# Research: sources/linux/drivers/net/ethernet/intel/libeth/Kconfig

## Purpose
`libeth/Kconfig` declares the common Ethernet helper libraries used by Intel drivers before those helpers are promoted to generic kernel APIs. It exposes `LIBETH` and `LIBETH_XDP` as tristate options for compile testing and dependency selection.

## Important APIs/Data Structures
- `config LIBETH`: common Ethernet library, `tristate`, visible under `COMPILE_TEST`, selects `PAGE_POOL`.
- `config LIBETH_XDP`: common XDP/XSk helper library, `tristate`, visible under `COMPILE_TEST`, selects `LIBETH`.

## Control Flow
Kconfig evaluation selects whether `libeth.o` and `libeth_xdp.o` are built. `LIBETH_XDP` automatically pulls in `LIBETH`, and `LIBETH` pulls in page-pool support.

## Dependencies
- Depends on Kbuild/Kconfig infrastructure.
- Selects kernel `PAGE_POOL` for Rx buffer management.
- `LIBETH_XDP` depends on the base libeth option through `select LIBETH`.

## Integration Points
- Paired with `libeth/Makefile`, which maps these symbols to object files.
- Other Intel drivers or libraries can select these symbols to consume exported `LIBETH` or `LIBETH_XDP` namespace helpers.

## Risks
- The options are only user-visible for `COMPILE_TEST`; production driver configs must select them explicitly.
- Missing `PAGE_POOL` selection would break `rx.c`; missing `LIBETH` selection would break XDP helper linkage.

## Test/Build Signals
- `make oldconfig`/`menuconfig` should show the options under compile-test contexts.
- Build signals are creation of `libeth.o` for `CONFIG_LIBETH` and `libeth_xdp.o` for `CONFIG_LIBETH_XDP`.
