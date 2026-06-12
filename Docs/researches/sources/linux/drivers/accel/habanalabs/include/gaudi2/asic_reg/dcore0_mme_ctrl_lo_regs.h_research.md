# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_regs.h

## Purpose
This header is the primary address map for the low MME control block. It ties together status, command, sync-object, descriptor window selectors, queue-management stalls, rate-limiter tuning, protocol control, EU/SBTE controls, counters, and debug/perf registers.

## Important APIs/Data Structures
The file exports 70 register-address macros covering the block from 0x40CB000 through 0x40CB4EC. Early entries include `ARCH_STATUS`, `CMD`, and sync-object registers; midrange entries cover tensor/stream selectors and shadow or threshold controls; later entries expose PCU rate-limiter knobs, protection/EU/SBTE controls, counters, and clock/perf-related registers.

## Control Flow
This file defines the control-flow spine for the MME low controller. Software reads status, populates descriptor subwindows through sibling headers, writes command and pacing registers, then observes counters or status registers here to detect completion, stall, or readiness.

## Dependencies
The header has no C-level dependencies, but most consumers will pair it with `dcore0_mme_ctrl_lo_masks.h` to manipulate fields safely. It also depends semantically on the descriptor headers that occupy the `ARCH_*` windows referenced here.

## Integration Points
This header integrates with every listed `dcore0_mme_ctrl_lo_arch_*` header and with `dcore0_mme_ctrl_lo_mme_axuser_regs.h`. It is the single point where the descriptor fragments turn into actual hardware programming operations.

## Risks
Because it spans both command and observability state, accidental writes to the wrong address can have immediate side effects. The broad scope also makes version skew dangerous: stale address macros would invalidate all descriptor and status handling built on top of them.

## Test/Build Signals
Strong signals are register smoke tests, idle-to-busy-to-idle status transitions, counter movement during execution, and successful field decoding when paired with the mask header. Compilation alone only proves the symbols exist.

