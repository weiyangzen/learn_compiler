# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/arm-smccc.h

## Purpose
This header wraps SMCCC SMC calls made from nVHE hyp code so tracing hooks mark the temporary exit from hyp context and re-entry afterward.

## Important APIs/Data Structures
- Defines the macros `hyp_smccc_1_1_smc(...)` and `hyp_smccc_1_2_smc(...)`.
- Uses `trace_hyp_exit()` and `trace_hyp_enter()` with `HYP_REASON_SMC`.

## Control Flow
- Each macro emits a trace-exit event, invokes the corresponding generic `arm_smccc_*_smc()` helper, and then emits a trace-enter event on return.

## Dependencies
- Includes `asm/kvm_hypevents.h` and `linux/arm-smccc.h`.

## Integration Points
- nVHE code that must call firmware via SMC can use these wrappers without manually instrumenting tracing state.

## Risks
- These are macros, so misuse in unusual expression contexts could be awkward.
- Trace hooks assume SMC is a valid reason to report a temporary hyp exit.

## Test/Build Signals
- Build-time signal is simple macro expansion.
- Runtime visibility is through hyp trace streams when EL2 tracing is enabled.
