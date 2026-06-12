# Research: sources/linux/drivers/i2c/busses/i2c-piix4.h

## Purpose

This header defines the shared register offsets, constants, state structure, and exported helper prototypes for PIIX4/SB800 SMBus support. It lets companion code use the same SMBus register-address macros and SB800 port-selection/region helpers as `i2c-piix4.c`.

## Important APIs and Data Structures

The `SMBHSTSTS`, `SMBHSTCNT`, `SMBHSTCMD`, `SMBHSTADD`, `SMBHSTDAT0`, `SMBHSTDAT1`, `SMBBLKDAT`, and related macros expand to offsets from a local variable named `piix4_smba`. This is a deliberate C macro convention used by functions that pass or define an SMBus base address.

`PIIX4_BLOCK_DATA` defines the block transaction command value. `struct sb800_mmio_cfg` records the mapped MMIO selector address and whether SB800 selection should use MMIO instead of index I/O ports. Public prototypes cover port selection, transaction execution, and SB800 selector-region request/release.

## Control Flow

The header itself has no runtime control flow. Its macros are evaluated in caller functions when programming SMBus host registers. Its prototypes describe helper calls that request the SB800 selector resource, switch ports, run a transaction, and release the resource.

## Dependencies

The header includes `linux/types.h` and references `struct i2c_adapter` and `struct device` through function prototypes, relying on including translation units to have suitable declarations. It is tightly coupled to `i2c-piix4.c` and any other PIIX4 namespace users.

## Integration Points

The exported functions are namespaced as `PIIX4_SMBUS` in the implementation. Any module using these helpers must import or otherwise satisfy that namespace. The macros integrate with raw I/O helpers such as `inb_p()` and `outb_p()` by yielding absolute I/O-port addresses.

## Risks

The register macros depend on an in-scope identifier named `piix4_smba`; using them in a function with a differently named base variable will fail or accidentally bind to the wrong symbol. The header exposes low-level chipset access primitives, so callers must follow the request/select/restore/release ordering used by the main driver.

## Test and Build Signals

Build validation should compile all include users and catch missing declarations for `struct i2c_adapter` or `struct device`. ABI-like validation is ensuring exported prototypes match `i2c-piix4.c`, the namespace remains correct, and callers use the macros only where a valid `piix4_smba` base exists.
