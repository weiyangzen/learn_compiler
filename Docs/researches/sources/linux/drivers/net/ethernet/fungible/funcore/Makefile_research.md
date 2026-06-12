# Research: sources/linux/drivers/net/ethernet/fungible/funcore/Makefile

## Purpose
Describes how the Fungible common core service module is built.

## Important APIs/Data Structures
- `obj-$(CONFIG_FUN_CORE) += funcore.o` creates the core object/module when selected.
- `funcore-y := fun_dev.o fun_queue.o` links PCI/admin-device services and queue helpers into one core binary.

## Control Flow
When `CONFIG_FUN_CORE` is enabled, kbuild compiles `fun_dev.c` and `fun_queue.c`, then links them into `funcore.o` for built-in or module output depending on the tristate value.

## Dependencies
The two C files depend on Linux PCI, DMA, IRQ, NVMe register definitions, sbitmap, and Fungible HCI definitions in local headers.

## Integration Points
Provides exported symbols consumed by `funeth` and any other Fungible function drivers: device enable/disable, admin command submission, resource destruction/binding, IRQ reservation, queue allocation, and CQ processing.

## Risks
All core services are linked unconditionally once `FUN_CORE` is enabled. If a consumer needs only queue helpers, it still takes the full admin/PCI service module. Symbol export compatibility between `fun_dev.c`, `fun_queue.c`, and `funeth` must remain synchronized.

## Test/Build Signals
Successful builds should compile `fun_dev.o` and `fun_queue.o` and link `funcore.o` with no unresolved local references. Module builds should expose the expected exported core symbols for `funeth`.
