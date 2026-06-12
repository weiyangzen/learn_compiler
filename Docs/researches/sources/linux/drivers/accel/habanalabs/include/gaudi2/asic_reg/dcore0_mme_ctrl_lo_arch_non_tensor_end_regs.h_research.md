# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_non_tensor_end_regs.h

## Purpose
This header defines the trailing control registers for the low MME non-tensor descriptor. It captures convolution parameters, loop counts, rate limiting, sync-object addresses, user/perf metadata, spare fields, and workload identification.

## Important APIs/Data Structures
The substantive API is a 24-register descriptor tail spanning 0x40CB280 through 0x40CB2DC. Notable fields include convolution size/address, outer-loop and iteration controls, `SB_REPEAT`, `FP8_BIAS`, `RATE_LIMITER`, `USER_DATA`, perf event in/out selectors, sync-object addresses, spare master/slave words, and `WKL_ID`.

## Control Flow
The file has no code paths, but it clearly sits late in descriptor assembly. After base/tensor/AGU state is prepared, software fills these execution-tail knobs to shape looping, pacing, synchronization, and observability before issuing the command.

## Dependencies
No header includes are required. The semantic dependencies are stronger: many fields here only make sense when paired with the sync-object registers and command/status masks in the top-level control headers.

## Integration Points
This header integrates with `dcore0_mme_ctrl_lo_arch_non_tensor_start_regs.h`, `dcore0_mme_ctrl_lo_regs.h`, and `dcore0_mme_ctrl_lo_masks.h`, plus the tensor and AGU descriptor slices that make up the rest of the same programming packet.

## Risks
This is one of the riskiest descriptor fragments because it mixes algorithmic controls, pacing, synchronization, and scratch fields. Misprogrammed loop counts or rate limiting can hang or throttle execution, while incorrect sync-object addresses can break cross-engine ordering.

## Test/Build Signals
Build signal is again only symbol presence. Runtime signals are richer here: workload IDs in logs, perf-event activity, correct slave/master sync-object behavior, and absence of stalls caused by invalid loop or limiter settings.

