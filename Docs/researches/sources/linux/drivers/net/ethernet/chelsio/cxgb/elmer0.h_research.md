# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/elmer0.h

## Purpose

`elmer0.h` is the register and bitfield description for the ELMER0 external support logic used by the Chelsio T1/T2 cxgb driver. It names the ELMER0 register window, the per-port MI1 MDIO controller registers, generic GPIO bits, and MI1 operation codes. The file is pure interface data: it has no executable logic, but several driver components rely on these constants when they access external MAC/PHY devices through TPI.

## Important APIs/Data Structures

- `ELMER0_XC2S300E_6FT256_C` and `ELMER0_XC2S100E_6TQ144_C` identify supported ELMER0 FPGA/device variants.
- `A_ELMER0_VERSION`, `A_ELMER0_PHY_CFG`, `A_ELMER0_INT_ENABLE`, `A_ELMER0_INT_CAUSE`, `A_ELMER0_GPI_CFG`, `A_ELMER0_GPI_STAT`, and `A_ELMER0_GPO` define global ELMER0 register offsets.
- `A_ELMER0_PORT{0..3}_MI1_{CFG,ADDR,DATA,OP}` define four MI1 MDIO register blocks.
- The `S_`, `M_`, `V_`, and `G_` macros encode and decode MI1 control fields such as enable, invert, preamble, start-of-frame, clock divider, PHY address, register address, data, operation, autoincrement, and busy state.
- `ELMER0_GP_BIT0` through `ELMER0_GP_BIT19` provide symbolic GPIO masks used as interrupt, reset, LED, clock, and laser control bits by the implementation files in this work item.
- `MI1_OP_DIRECT_*` and `MI1_OP_INDIRECT_*` define MI1 operation values for direct and indirect MDIO access.

## Control Flow

This header does not implement control flow. It supports control flows in the driver that first compute an ELMER0/TPI address, then call TPI accessors such as `t1_tpi_read()`, `t1_tpi_write()`, `__t1_tpi_read()`, or `__t1_tpi_write()`. Callers use the macros here to configure MI1 transactions, mask external interrupt lines, toggle GPIO reset pins, drive serial clock/data lines, or acknowledge interrupt causes.

## Dependencies

`elmer0.h` is self-contained except for standard integer expectations supplied by the including C files. It is included by the PCI front end, PHY drivers, and PM3393 MAC implementation in this group. Its register constants are meaningful only with the cxgb adapter TPI access path and the hardware register map defined elsewhere in the listed files.

## Integration Points

- `cxgb2.c` uses `A_ELMER0_GPO` and GPIO bits indirectly during T1B clock programming and board reset paths.
- `mv88e1xxx.c`, `mv88x201x.c`, and `my3126.c` use ELMER0 interrupt and GPO registers for PHY interrupt routing, reset, LED, and laser control.
- `pm3393.c` uses ELMER0 interrupt and GPO registers for PM3393 external interrupt handling and reset sequencing.
- The MI1 register definitions form the low-level address vocabulary for MDIO helpers used by PHY code.

## Risks

The main risk is bit ownership: the same `A_ELMER0_GPO` register carries unrelated reset, LED, serial clock, serial data, laser, and activity bits. Callers must preserve unrelated bits with read-modify-write sequences. The generic `ELMER0_GP_BIT*` names do not document board-specific meaning, so mistakes are easy during maintenance. TPI access serialization is also essential for code that bit-bangs hardware signals.

## Test/Build Signals

Build coverage is compile-time: undefined register or mask names in users of this header would fail the cxgb build. Runtime confidence comes from successful PHY reset/interrupt handling, PM3393 reset, T1B clock switching, link LED behavior, and absence of stuck external interrupt lines. There are no direct unit tests for this header.
