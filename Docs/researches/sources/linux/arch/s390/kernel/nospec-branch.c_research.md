# Research: sources/linux/arch/s390/kernel/nospec-branch.c

## Purpose
Owns the runtime policy and text-rewrite support for s390 Spectre-v2 mitigations, balancing hardware etokens, expoline usage, and limited-branch-prediction (`nobp`) mode.

## Important APIs/Data Structures
- Global state: `int nobp` and, under `CONFIG_EXPOLINE`, `int nospec_disable`.
- Boot parameter handlers: `nobp_setup_early`, `nospec_setup_early`, `nospectre_v2_setup_early`, `spectre_v2_setup_early`.
- Reporting/init helpers: `nospec_report()`, `nospec_auto_detect()`, `nospec_init_branches()`.
- Text rewrite helpers: `__nospec_revert()` and exported `nospec_revert()`.

## Control Flow
- Early boot parameters set or clear `nobp` and expoline disablement before most code executes.
- `nospec_auto_detect()` chooses between hardware etokens, expolines, and `nobp` based on facility bits and global mitigation policy.
- `nospec_report()` prints the selected mitigation mode at `arch_initcall` time.
- `nospec_revert()` scans relocation-like offset tables that point to expoline call/return sites; when expolines are disabled it rewrites those callsites back to direct branch or `basr` forms.
- `nospec_init_branches()` applies that reversion to both call and return sections in the core kernel.

## Dependencies
- Depends on facility probing, mitigation policy helpers, module support, CPU boot-parameter parsing, and s390 kernel text patching.

## Integration Points
- `module.c` reuses `nospec_revert()` for module `.s390_indirect*` and `.s390_return*` sections.
- `ftrace.c` and `mcount.S` consume the shared mitigation state when choosing trampoline implementations.
- Sysfs exposure of mitigation status is provided separately by `nospec-sysfs.c`.

## Risks
- Mitigation correctness depends on both policy and text rewriting staying in sync with compiler-emitted expoline sequences.
- The revert scanner expects specific instruction encodings for expoline thunks; toolchain changes could invalidate the pattern matching.
- Boot parameters can intentionally reduce mitigation strength, so policy bugs have security impact rather than just functional impact.

## Test/Build Signals
- Boot logs from `nospec_report()` are a primary runtime signal.
- Validation requires comparing behavior under `nobp`, `nospec`, `nospectre_v2`, and `spectre_v2=` parameter combinations.
- No local tests are present; confidence comes from boot-time messaging and correct instruction rewriting.
