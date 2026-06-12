# Research: sources/linux/drivers/net/ethernet/intel/libeth/Makefile

## Purpose
`libeth/Makefile` maps libeth Kconfig symbols to the base common Ethernet library object and the XDP/XSk extension object.

## Important APIs/Data Structures
- `obj-$(CONFIG_LIBETH) += libeth.o`
- `libeth-y := rx.o` and `libeth-y += tx.o`
- `obj-$(CONFIG_LIBETH_XDP) += libeth_xdp.o`
- `libeth_xdp-y += xdp.o` and `libeth_xdp-y += xsk.o`

## Control Flow
Kbuild collects `rx.o` and `tx.o` into `libeth.o` when `CONFIG_LIBETH` is enabled. It separately collects `xdp.o` and `xsk.o` into `libeth_xdp.o` when `CONFIG_LIBETH_XDP` is enabled.

## Dependencies
- Driven by the symbols declared in `libeth/Kconfig`.
- The split mirrors symbol namespaces: base code exports `LIBETH`, XDP/XSk code exports `LIBETH_XDP` and imports `LIBETH`.

## Integration Points
- Base `libeth.o` provides Rx buffer management, Tx completion dispatch, and attach hooks.
- `libeth_xdp.o` registers XDP attach ops at module init so base Tx completion can call XDP/XSk slowpaths through static calls.

## Risks
- Moving files between objects can break module namespace imports or static-call attachment semantics.
- Building `libeth_xdp.o` without `libeth.o` would fail; Kconfig prevents that by selecting `LIBETH`.

## Test/Build Signals
- Build output should show `libeth.o` containing `rx.o`/`tx.o`, and `libeth_xdp.o` containing `xdp.o`/`xsk.o` when enabled.
- `modpost` should validate exported symbol namespaces and module imports.
