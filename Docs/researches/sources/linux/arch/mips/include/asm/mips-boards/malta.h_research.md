# Research: sources/linux/arch/mips/include/asm/mips-boards/malta.h

## Purpose
This header defines Malta board address constants, I/O port base helpers, peripheral register locations, and selected SoC integration points such as GIC, CPC, and GCMP placement.

## Important APIs/data structures
- Interrupt-controller bases: `MIPS_MSC01_IC_REG_BASE`, `MIPS_SOCITSC_IC_REG_BASE`.
- Port-base macros: `MALTA_GT_PORT_BASE`, `MALTA_BONITO_PORT_BASE`, `MALTA_MSC_PORT_BASE`.
- Inline helpers `get_gt_port_base()` and `get_msc_port_base()` that read hardware configuration registers and `ioremap()` the resulting windows.
- Address constants for `GCMP_BASE_ADDR`, `GIC_BASE_ADDR`, `CPC_BASE_ADDR`, `MSC01_BIU_REG_BASE`.
- RTC and Super I/O definitions like `MALTA_RTC_ADR_REG`, `MALTA_RTC_DAT_REG`, `SMSC_CONFIG_*`.
- `malta_dt_shim()`: external DT shim hook.

## Control flow
1. Port-base helpers read GT64120 or MSC01 registers.
2. They derive a physical I/O window base and `ioremap()` 64 KiB of space.
3. Board code uses the resulting port base for legacy I/O accesses.
4. Other constants route initialization toward GIC/CPC/GCMP/RTC/Super-I/O blocks.

## Dependencies
- Includes `addrspace.h`, `io.h`, `msc01_pci.h`, and `gt64120.h`.
- Depends on `GT_READ`, `MSC_READ`, and `ioremap()`.

## Integration points
- Used heavily by Malta board setup, PCI/interrupt initialization, legacy port-I/O setup, and DT shimming.
- Connects generic MIPS CPS/GIC/CPC code to Malta's fixed base addresses.

## Risks
- The helper macros perform live `ioremap()` calls on evaluation, so repeated use can be expensive or leaky if not cached by the caller.
- Raw board constants are only valid for Malta and closely related systems.
- Correct operation depends on external bridge registers already being accessible when queried.

## Test/build signals
- Build signal is successful inclusion in Malta platform code with bridge helpers available.
- Runtime signals are functioning legacy I/O, RTC access, interrupt-controller discovery, and DT shim behavior.
