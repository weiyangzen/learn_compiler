# Research: sources/linux/drivers/comedi/drivers/addi_tcw.h

## Purpose
This header defines the generic register offsets and bit fields for ADDI-DATA timer/counter/watchdog (TCW) blocks used by multiple low-level Comedi drivers.

## Important APIs/Data Structures
- Register offsets: `ADDI_TCW_VAL_REG`, `ADDI_TCW_SYNC_REG`, `ADDI_TCW_RELOAD_REG`, `ADDI_TCW_TIMEBASE_REG`, `ADDI_TCW_CTRL_REG`, `ADDI_TCW_STATUS_REG`, `ADDI_TCW_IRQ_REG`, `ADDI_TCW_WARN_TIMEVAL_REG`, `ADDI_TCW_WARN_TIMEBASE_REG`.
- Control bits/macros: `ADDI_TCW_CTRL_*`, `ADDI_TCW_SYNC_*`, `ADDI_TCW_STATUS_*`, `ADDI_TCW_IRQ`.
- No functions or structs; this is a pure constants header.

## Control Flow
There is no executable control flow. Drivers include this header and translate Comedi `INSN_CONFIG`, read, or write operations into register accesses using these offsets and bit definitions. The macros support watchdog arming/disarming, timer/counter mode control, interrupt enable, trigger/gate configuration, and status decoding.

## Dependencies
- Relies on `BIT()` macro availability from Linux headers included by consumers.
- Consumed by drivers such as `addi_watchdog.c` and `addi_apci_1564.c`.

## Integration Points
This header is the shared vocabulary that lets multiple ADDI-DATA drivers manipulate timer/counter/watchdog hardware consistently. It is especially important for drivers that expose timer or counter subdevices without implementing their own bespoke register maps.

## Risks
- The header is intentionally generic, so individual drivers still need to know which registers are valid for a given board and function block.
- If hardware revisions diverge from these generic definitions, drivers may compile cleanly but access the wrong offsets.

## Test/Build Signals
- Build success depends on consumers including Linux headers that provide `BIT()`.
- Runtime validation comes indirectly through the drivers that use these constants; incorrect behavior often points back to mismatched TCW semantics.
