# Research: sources/linux/crypto/async_tx/Makefile

## Purpose
Maps async transaction feature Kconfig symbols to the object files that implement the async core, memcpy, XOR, PQ, RAID-6 recovery, and optional raid6 test support.

## Important APIs/data structures
- `obj-$(CONFIG_ASYNC_CORE) += async_tx.o`
- `obj-$(CONFIG_ASYNC_MEMCPY) += async_memcpy.o`
- `obj-$(CONFIG_ASYNC_XOR) += async_xor.o`
- `obj-$(CONFIG_ASYNC_PQ) += async_pq.o`
- `obj-$(CONFIG_ASYNC_RAID6_RECOV) += async_raid6_recov.o`
- `obj-$(CONFIG_ASYNC_RAID6_TEST) += raid6test.o`

## Control flow
- No runtime behavior; build-only orchestration.
- Determines which helper layers become available to kernel RAID and DMA users based on Kconfig selections.

## Dependencies
- Consumes the symbols defined in `async_tx/Kconfig`.

## Integration points
- Shows the feature decomposition of the async transaction subsystem.
- Makes clear that `async_tx.c` is the shared core, while higher-level helpers remain separately selectable.

## Risks
- Build composition errors or missing feature symbols would remove expected helper exports without changing the helper source files themselves.

## Test/build signals
- Build signal: authoritative object map for the listed async_tx source files.
- Test signal: optional `raid6test.o` can be built when the separate raid6 test symbol is enabled.
