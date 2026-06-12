# Research: sources/linux/drivers/net/ethernet/intel/e1000/e1000_osdep.h

## Purpose
`e1000_osdep.h` is the operating-system dependency shim for the legacy e1000 hardware layer. It provides Linux I/O access primitives and register-access macros used by the OS-independent-ish e1000 hardware code and the Linux driver.

The header has no executable functions. Its main job is to turn hardware register names into MMIO, flash, and configuration-storage reads/writes while hiding the register-offset split between 82542-era devices and 82543-and-newer devices.

## Important APIs/data structures
The file defines configuration RAM and flash access helpers: `CONFIG_RAM_BASE`, `GBE_CONFIG_OFFSET`, `GBE_CONFIG_RAM_BASE`, `GBE_CONFIG_BASE_VIRT`, `GBE_CONFIG_FLASH_WRITE()`, and `GBE_CONFIG_FLASH_READ()`.

The core MMIO macros are `er32(reg)` and `ew32(reg, value)`, which read and write registers relative to `hw->hw_addr`. They choose either `E1000_##reg` or `E1000_82542_##reg` based on `hw->mac_type >= e1000_82543`.

Array register helpers are provided for dword, word, and byte widths: `E1000_WRITE_REG_ARRAY()`, `E1000_READ_REG_ARRAY()`, `E1000_WRITE_REG_ARRAY_DWORD()`, `E1000_READ_REG_ARRAY_DWORD()`, `E1000_WRITE_REG_ARRAY_WORD()`, `E1000_READ_REG_ARRAY_WORD()`, `E1000_WRITE_REG_ARRAY_BYTE()`, and `E1000_READ_REG_ARRAY_BYTE()`.

Flush and flash helpers include `E1000_WRITE_FLUSH()`, `E1000_WRITE_ICH_FLASH_REG()`, `E1000_READ_ICH_FLASH_REG()`, `E1000_WRITE_ICH_FLASH_REG16()`, and `E1000_READ_ICH_FLASH_REG16()`.

The macros implicitly depend on a local variable named `hw` for `er32()`, `ew32()`, and `E1000_WRITE_FLUSH()`, or on an explicit hardware pointer argument named `a` for the array and flash helpers.

## Control flow
Control flow is macro-expanded at call sites. A register read such as `er32(STATUS)` expands to `readl()` from the mapped device BAR, using the legacy 82542 register offset only when the MAC type predates 82543. A write such as `ew32(TCTL, value)` follows the same offset selection and calls `writel()`.

Array helpers add an offset scaled by element width: dword helpers shift the index by two, word helpers shift by one, and byte helpers use the byte offset directly. Flash helpers address `hw->flash_address` plus the supplied register offset. `E1000_WRITE_FLUSH()` forces posted writes to reach the device by reading `STATUS`.

## Dependencies
The only direct include is `<asm/io.h>`, which provides `readl()`, `writel()`, `readw()`, `writew()`, `readb()`, `writeb()`, `ioread16_rep()`, `iowrite16_rep()`, and `phys_to_virt()` for this context.

The macros depend on e1000 register constants such as `E1000_STATUS`, `E1000_82542_STATUS`, and the corresponding named offsets for each register passed to the macro. They also depend on `struct e1000_hw` having at least `hw_addr`, `flash_address`, and `mac_type` fields, and on the `e1000_82543` enum value being ordered after the older 82542 MACs.

The configuration flash helpers assume a memory-like GBE configuration area at physical base `0x60000`. The flash read macro shifts the offset left by one, while the write macro uses the offset directly; callers must pass offsets in the expected unit.

## Integration points
This header is included by the e1000 hardware contract and is therefore visible to the legacy e1000 main driver and hardware helper implementation. It is the bridge from driver code that says "read STATUS" or "write RCTL" to actual Linux MMIO operations on the mapped PCI BAR.

The 82542 compatibility logic is an integration point with older hardware register maps. The same call sites can use `er32(RDH)` or `ew32(TDT, ...)` without repeating MAC-generation checks.

The flash macros integrate with ICH/flash-backed NVM access through `hw->flash_address`. The configuration RAM macros integrate with platform-specific GBE configuration storage via `phys_to_virt()` and repeated 16-bit I/O helpers.

## Risks
These macros evaluate arguments directly and rely on local variable names, so misuse is easy to hide at compile time. `er32()` and `ew32()` require a visible `struct e1000_hw *hw`; using them in a scope with a different or stale `hw` pointer would target the wrong mapping.

Register offset selection depends on `mac_type` ordering. If enum values are changed or a new legacy-like device is inserted incorrectly, the macros can select the wrong register map.

Because the helpers are low-level MMIO primitives, missing write flushes, wrong array index scaling, or incorrect flash offset units can cause subtle hardware failures. The repeated flash read/write macros also bypass higher-level locking, so callers must ensure any required synchronization.

`GBE_CONFIG_BASE_VIRT` uses `phys_to_virt()` on a fixed physical address. That is platform-sensitive and assumes the address range is valid and mapped in the way expected by this driver code.

## Test/build signals
Build confidence comes from compiling all e1000 code that expands these macros. Missing register constants, missing `hw` variables, or incompatible `struct e1000_hw` fields should fail compilation.

Runtime signals include successful MMIO register reads during probe, successful writes to interrupt, Tx/Rx, VLAN, and wake registers, proper behavior on 82542-era devices that need alternate offsets, and successful flash or configuration reads on platforms that exercise those helpers. Register dumps from `e1000_main.c` are a practical signal that `er32()` is reading sensible values from the mapped BAR.
