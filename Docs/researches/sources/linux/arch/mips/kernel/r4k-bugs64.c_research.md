# Research: sources/linux/arch/mips/kernel/r4k-bugs64.c

## Purpose
This file detects known 64-bit R4000/R4400-era CPU errata at boot and verifies that any required software workarounds are actually effective. It is defensive boot-time validation for hazardous arithmetic bugs.

## Important APIs/data structures
- Alignment/test helpers: `align_mod`, `mult_sh_align_mod`, `check_mult_sh`.
- Overflow test path: `do_daddi_ov`, `check_daddi`.
- Additional errata logic: `check_daddiu`.
- Public boot hooks: `check_bugs64_early()` and `check_bugs64()`.
- Diagnostic strings `bug64hit`, `nowar`, `r4kwar`, `daddiwar`.

## Control flow
The file runs handcrafted instruction sequences under controlled alignment to provoke specific CPU errata. `check_mult_sh()` tests multiply/shift corruption across all relevant cache-line offsets. `check_daddi()` temporarily installs an overflow exception handler, executes a known-bad `daddi` sequence, and confirms whether the exception fires with and without workaround assumptions. `check_daddiu()` performs a similar result-checking flow for the `daddiu` erratum. If a bug is present and the expected workaround is ineffective or disabled, the kernel panics because reliable operation is not possible.

## Dependencies
It depends on exception-vector installation, early boot CPU identification, trap entry support, local IRQ control, and precise inline assembly behavior. Configuration options such as `CONFIG_CPU_R4X00_BUGS64`, `CONFIG_CPU_R4000_WORKAROUNDS`, and `CONFIG_CPU_DADDI_WORKAROUNDS` gate how the results are interpreted.

## Integration points
`setup.c` calls the early and late bug-check hooks during architecture initialization. The file therefore sits in the boot path before the system is considered safe for normal execution.

## Risks
This code intentionally executes erratum-triggering instruction sequences. The logic must preserve interrupt state and restore exception vectors exactly. False negatives are especially dangerous because they would allow boot on CPUs that cannot execute correctly without enforced workarounds.

## Test/build signals
Successful builds need assembler support for the tested instruction forms and matching trap helpers. Runtime signals are boot log lines reporting whether each bug exists and whether the workaround is effective, with kernel panic on unsupported unsafe combinations.
