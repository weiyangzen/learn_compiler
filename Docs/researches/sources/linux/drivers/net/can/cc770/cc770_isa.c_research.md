# Research: sources/linux/drivers/net/can/cc770/cc770_isa.c

## Purpose
`cc770_isa.c` is the legacy ISA/PC-104 bus wrapper for CC770 and AN82527 CAN controllers. It creates platform devices from module parameters, maps I/O or memory resources, chooses register access methods, fills CC770 private configuration, and delegates CAN registration to the core.

## Important APIs/data structures
- Module parameter arrays define up to `MAXDEV` devices: `port`, `mem`, `irq`, `clk`, `cir`, `cor`, `bcr`, and `indirect`.
- Provides memory-mapped, direct port, and indirect port register access callbacks.
- Uses a global spinlock for indirect port address/data register sequences.
- Maintains `cc770_isa_devs[MAXDEV]` platform devices created at module init.

## Control flow
Module init validates parameter tuples, allocates platform devices, then registers a platform driver. Probe requests either a memory region or port region, maps memory if needed, allocates a CC770 netdevice, sets IRQ and register callbacks, derives clock/interface/bus/clockout settings, stores driver data, and calls `register_cc770dev()`. Remove unregisters the CAN device, releases mapped or port resources, and frees the netdevice.

## Dependencies
- Depends on `cc770.c` exports and `cc770.h` private layout.
- Uses ISA-style Linux resource APIs: `request_region()`, `request_mem_region()`, `ioremap()`, `inb()`, and `outb()`.
- Uses `linux/can/platform/cc770.h` for CPU interface and bus config bits.

## Integration points
- User-visible integration is through module parameters rather than device tree or PCI enumeration.
- `platform_set_drvdata()` links platform devices to CAN netdevices for removal.
- The core sees this wrapper only through populated `struct cc770_priv` callbacks and configuration fields.

## Risks
- Parameter mismatches can create invalid devices or fail module init; index zero can act as default for optional arrays.
- Indirect I/O requires serialized address/data cycles; missing locking would corrupt register access.
- Manual resource size differences between direct and indirect I/O must match hardware wiring.
- IRQs are requested as shared through `priv->irq_flags`.

## Test/build signals
- Build signal is module compilation with ISA CC770 support enabled.
- Runtime signals include module insertion with valid `port`/`mem` and `irq`, successful resource request, probe log with register base/IRQ, and `register_cc770dev()` success.
