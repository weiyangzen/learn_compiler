# Research: sources/linux/lib/stmp_device.c

## Purpose
`stmp_device.c` implements a reset helper for STMP-style hardware blocks. It sequences the soft-reset and clock-gate bits in a module reset register and reports timeout failures.

## Important APIs/Data Structures
- `stmp_reset_block(void __iomem *reset_addr)` is the exported API.
- `stmp_clear_poll_bit()` clears a register bit through the `STMP_OFFSET_REG_CLR` alias and waits for it to read back clear.
- The key bit masks are `STMP_MODULE_CLKGATE` and `STMP_MODULE_SFTRST`.

## Control Flow
The reset sequence clears and polls `SFTRST`, clears `CLKGATE`, sets `SFTRST`, waits for `CLKGATE` to become set, clears and polls `SFTRST` again, then clears and polls `CLKGATE`. Any timeout logs an error and returns `-ETIMEDOUT`; success returns zero.

## Dependencies
The file depends on MMIO accessors `readl()`/`writel()`, microsecond delays, errno values, export infrastructure, and STMP register offset definitions from `linux/stmp_device.h`.

## Integration Points
Platform or SoC drivers can call `stmp_reset_block()` during probe, resume, or error recovery to reset an IP block with this register convention.

## Risks
The helper busy-waits with a fixed loop count and `udelay(1)`, so it assumes hardware responds within that budget. The passed address must be a valid reset register base with SET/CLR aliases; using a wrong address can toggle unrelated hardware bits. There is no locking, so callers must serialize reset against active device use.

## Test/Build Signals
Build requires STMP device headers and MMIO support. Runtime validation is hardware-specific: successful reset returns zero; failures emit `module reset timeout`. No local selftest is present.
