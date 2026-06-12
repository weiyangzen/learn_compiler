# Research: sources/linux/tools/testing/selftests/x86/sigreturn.c

## Purpose
Exercises x86 sigreturn restoration of code/data segment selectors, stack selectors, and fault behavior across 16-, 32-, and 64-bit contexts.

## Important APIs/Data Structures
Defines LDT/GDT selector helpers `GDT3()`, `LDT3()`, `add_ldt()`, `setup_ldt()`, `struct selectors`, ucontext selector accessors, `cs_bitness()`, `is_valid_ss()`, signal handlers, and test drivers `test_nonstrict_ss()`, `test_valid_sigreturn()`, and `test_bad_iret()`.

## Control Flow
Setup creates LDT descriptors and records selector values. Signal handlers edit saved ucontexts, request specific CS/SS combinations, and capture resulting registers. The main loop tests valid sigreturn paths, non-strict SS restoration, and intentionally invalid IRET cases, counting errors for unexpected selector restoration or fault delivery.

## Dependencies
Uses `modify_ldt`, raw syscall access, ucontext register layouts, signal delivery, segment selector rules, and x86-specific constants for 16/32/64-bit compatibility.

## Integration Points
Targets kernel signal-return validation, descriptor-table compatibility, IRET fault handling, and ABI flags such as `UC_SIGCONTEXT_SS` and `UC_STRICT_RESTORE_SS`.

## Risks
Very architecture-specific and sensitive to descriptor privilege bits, CPU mode availability, libc ucontext definitions, and kernel changes in strict SS restoration semantics.

## Test/Build Signals
A passing run reaches `main()` completion with `nerrs == 0`; failures print mismatched selectors, trap numbers, or invalid sigreturn outcomes.
