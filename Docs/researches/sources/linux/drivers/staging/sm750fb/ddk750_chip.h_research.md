# Research: sources/linux/drivers/staging/sm750fb/ddk750_chip.h

## Purpose
`ddk750_chip.h` declares the public chip-management API for the SM750 DDK layer and provides MMIO read/write helpers. It defines logical chip types, PLL clock types, PLL parameter storage, and hardware initialization parameters.

## Important APIs/Data Structures
- `DEFAULT_INPUT_CLOCK` is the 14.318181 MHz reference clock used for PLL calculations.
- `SM750LE_REVISION_ID` identifies the LE variant revision.
- `extern void __iomem *mmio750` is the mapped MMIO base used by `peek32()` and `poke32()`.
- `peek32()` wraps `readl(addr + mmio750)` and `poke32()` wraps `writel(data, addr + mmio750)`.
- `enum logical_chip_type` distinguishes unknown, SM718, SM750, and SM750LE hardware.
- `enum clock_type` names PLL targets: MXCLK, primary, secondary, VGA0, and VGA1.
- `struct pll_value` stores PLL target, input frequency, and M/N/OD/POD fields.
- `struct initchip_param` controls power mode, chip/memory/master clocks, engine shutdown, and memory reset.
- Public functions include chip type setters/getters, PLL calculation/formatting, framebuffer memory-size detection, and hardware init.

## Control Flow
This header's runtime behavior is limited to inline MMIO helpers. All higher-level control flow is implemented in `ddk750_chip.c`, which consumes the enums and structures declared here.

## Dependencies
The header includes Linux I/O, I/O port, and uaccess headers. It relies on `mmio750` being initialized by higher-level framebuffer code before any `peek32()`/`poke32()` call. Register offsets are supplied by users through `ddk750_reg.h` or other included headers.

## Integration Points
`ddk750_chip.c`, `ddk750_mode.c`, `ddk750_display.c`, and `ddk750_power.c` all use the MMIO helpers and chip type API. Higher-level SM750 initialization code builds an `initchip_param` and calls `ddk750_init_hw()`, then mode code uses `struct pll_value` for clock setup.

## Risks
- `peek32()` and `poke32()` perform no null or range checks on `mmio750`.
- The helpers use `u32 addr` offsets added to a `void __iomem *` base; this follows local style but depends on compiler/kernel pointer arithmetic support.
- `struct initchip_param` uses MHz units for clock fields, while PLL code expects Hz after conversion by implementation.
- The global `mmio750` makes the DDK layer single-device oriented unless carefully managed by the caller.

## Test/Build Signals
- Header self-build tests should include this header after register definitions and verify inline helpers compile.
- Runtime hardware tests must verify `mmio750` is mapped before DDK calls.
- PLL API tests should validate `struct pll_value` fields after calls for primary, secondary, and MXCLK PLL types.
- Multi-device review should check whether global MMIO state is acceptable for the driver model.
