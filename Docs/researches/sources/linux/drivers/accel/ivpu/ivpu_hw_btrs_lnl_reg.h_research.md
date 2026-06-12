# Research: sources/linux/drivers/accel/ivpu/ivpu_hw_btrs_lnl_reg.h

## Purpose
Defines the Lunar Lake-style buttress register map used for IVPU PLL control, interrupt reporting, ATS/CFI/IMR diagnostics, D0i3, telemetry, tile fuses, and PCODE mailbox interaction.

## Important APIs/Data Structures
- Interrupt registers and masks: `VPU_HW_BTRS_LNL_INTERRUPT_STAT`, local/global mask registers, and error-class bits.
- Diagnostic registers: ATS logs and clear, CFI0/1 logs and clear, IMR error logs and clear.
- Port arbitration weight registers.
- PCODE mailbox status/shadow registers with command and parameter fields.
- Workpoint payload and command registers, PLL/CDYN registers, tile/frequency fuse registers, and `VPU_STATUS`.
- Power-state and telemetry registers: `IP_RESET`, `D0I3_CONTROL`, `VPU_TELEMETRY_*`.

## Control Flow
The file itself is declarative. `ivpu_hw_btrs.c` uses it to:
1. Issue and poll workpoint requests.
2. Detect readiness, idle state, clock-resource ownership, and platform type.
3. Enter/exit D0i3 and reset the IP.
4. Decode and clear interrupt sources.
5. Exchange DCT status through mailbox shadow/status fields.

## Dependencies
- Includes `<linux/bits.h>`.
- Consumed directly by `ivpu_hw_btrs.c`.

## Integration Points
- Supplies the LNL branch for most buttress behaviors in `ivpu_hw_btrs.c`.
- Telemetry offsets and sizes propagate into firmware boot parameters through higher layers.

## Risks
- This map underpins many safety-critical power and reset flows, so bad offsets or masks would be highly disruptive.
- The large number of error log registers means diagnosis quality depends on keeping the decode logic aligned with this header.

## Test/Build Signals
- Build signal is successful compilation of LNL buttress code.
- Runtime signals are working PLL transitions, D0i3 transitions, telemetry readback, mailbox-based DCT handling, and meaningful interrupt diagnostics.
