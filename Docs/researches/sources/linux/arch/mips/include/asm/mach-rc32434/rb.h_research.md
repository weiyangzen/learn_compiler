# Research: sources/linux/arch/mips/include/asm/mach-rc32434/rb.h

## Purpose
This header captures board-level constants and small data structures for the IDT RC32434 "rb" platform. It gives drivers and platform setup code fixed offsets for device windows, register base addresses, latch control bits, and container structs used to represent mapped device state.

## Important APIs/data structures
- `REGBASE`, `IDT434_REG_BASE`, `UART0BASE`, `DEV*`, `BTCS`, `BTCOMPARE`: raw physical/register offsets for the board integration layer.
- Latch bit macros such as `LO_WPX`, `LO_ALE`, `LO_CLE`, `LO_SPICS`, `LO_ULED`: symbolic bit positions for a board latch or glue-logic register.
- `BIT_TO_MASK(x)`: convenience macro reused by other RC32434 headers.
- `struct dev_reg`: groups `base`, `mask`, `ctl`, and `timing` words for external device windows.
- `struct korina_device`: stores a logical device name, MAC address, and bound `struct net_device *`.
- `struct mpmc_device`: encapsulates memory-mapped controller state with a spinlock and MMIO base.
- `set_latch_u5()` / `get_latch_u5()`: exported board-specific latch accessors.

## Control flow
There is no executable control flow in the file. Runtime code includes this header to:
1. Translate symbolic register names into MMIO addresses.
2. Use the small structs as shared layout contracts between board setup and drivers.
3. Call the external latch helpers to update glue logic atomically.

## Dependencies
- Implicitly depends on MIPS address-space helpers such as `KSEG1ADDR`.
- Uses kernel types and forward declarations supplied elsewhere: `u32`, `spinlock_t`, `void __iomem`, and `struct net_device`.
- `BIT_TO_MASK` is consumed by sibling RC32434 headers like `timer.h`.

## Integration points
- Board bring-up code maps `REGBASE`/`IDT434_REG_BASE` into uncached space.
- Network/platform code can populate `struct korina_device` to bind MAC metadata to Linux netdev instances.
- Flash/NAND/glue logic drivers can share the latch bit definitions and the `set_latch_u5()` API.

## Risks
- The header performs raw address arithmetic and assumes the board lives at fixed addresses; reuse on a different RC32434 wiring would silently misprogram hardware.
- `struct korina_device` stores a mutable `char *name`, not a `const char *`, which can invite accidental writes to static strings.
- The header relies on external includes for several types, so inclusion order matters.

## Test/build signals
- Build-time signal is mostly successful inclusion from platform and driver code with the required MIPS and networking types in scope.
- Runtime validation would come from successful MMIO access to the latch/device windows and correct device registration on RC32434-based boards.
