# Research: sources/llvm-project/lldb/source/Plugins/Process/Utility/lldb-loongarch-register-enums.h

## Purpose
This header defines LLDB internal register numbers for LoongArch. Comments state that GPR enum values follow Linux `user_regs_struct` order and are used as byte-offset indices by consumers.

## Important APIs/data structures
The anonymous enum defines GPRs `r0`-`r31`, `orig_a0`, `pc`, `badv`, reserved slots through `gpr_last_loongarch`, ABI aliases such as `zero`, `ra`, `tp`, `sp`, `a0`-`a7`, temporaries, frame pointer, and saved registers, FPRs plus condition-code and control registers, LSX vector registers `vr0`-`vr31`, LASX vector registers `xr0`-`xr31`, and `k_num_registers_loongarch`.

## Control flow
There is no runtime control flow. Sequential enum values encode architectural order and group boundaries. Some aliases are assigned to existing enum values instead of consuming new values.

## Dependencies
The file has only a header guard and no namespace. Consumers must include it where global enum constants are acceptable.

## Integration points
LoongArch register info tables and native contexts use these constants for LLDB register-kind values and offset calculations. The ABI aliases support generic register naming without duplicating physical registers.

## Risks
Because enum values are used as byte-offset indices, reordering is higher risk than in purely symbolic enums. The absence of a namespace can cause collisions if included in broad contexts. Reserved GPR slots must remain aligned with kernel ABI expectations.

## Test/build signals
Tests should verify Linux ptrace register ordering, ABI alias lookup, FPR/FCSR/FCC registers, LSX/LASX vector register ranges, and table count agreement with `k_num_registers_loongarch`.
