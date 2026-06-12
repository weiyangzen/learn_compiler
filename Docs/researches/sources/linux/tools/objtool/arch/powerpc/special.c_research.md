# Research: sources/linux/tools/objtool/arch/powerpc/special.c

## Purpose

`special.c` is the PowerPC placeholder for architecture-specific objtool special-section behavior. It defines the required hooks for alternative relocation support, switch-table discovery, and CPU feature-name formatting.

## Important APIs and Data Structures

- `arch_support_alt_relocation()` is present but aborts with `exit(-1)`.
- `arch_find_switch_table()` is present but aborts with `exit(-1)`.
- `arch_cpu_feature_name()` returns `NULL`, so feature numbers are printed numerically when needed.

## Control Flow

There is no implemented special-section control flow beyond immediate aborts for alternative relocation and switch-table queries. CPU feature-name lookup is a constant `NULL` return.

## Dependencies

The file includes generic special-section and builtin headers plus standard string/stdlib headers. It depends on generic code calling only hooks that are supported by the selected PowerPC objtool mode.

## Integration Points

`check.c` can call `arch_support_alt_relocation()` during alternative validation and `arch_find_switch_table()` when resolving dynamic jumps. `disas.c` can call `arch_cpu_feature_name()` through alternative-name formatting.

## Risks

Any PowerPC objtool action that reaches the aborting hooks terminates the process. Switch statement validation and alternatives with relocation checks are therefore incomplete for this subset. Returning `NULL` for feature names is safe but reduces diagnostic readability.

## Test and Build Signals

Build signals are simple successful compilation. Runtime signals include avoiding unsupported option combinations that require switch-table discovery or alternative relocation validation, or else observing the intentional aborts as evidence that PowerPC support is incomplete.
