# Research: sources/linux/tools/testing/selftests/powerpc/mm/Makefile

## Purpose
Builds the PowerPC memory-management selftests covering huge pages, subpage protections, SAO, segv errors, wild branches, large VM behavior, pkeys, stack expansion, and code patching stress.

## Important APIs/Data Structures
Defines `TEST_GEN_PROGS`, `TEST_PROGS`, `TEST_GEN_PROGS_EXTENDED`, `TEST_GEN_FILES`, special CFLAGS, and per-target source dependencies. The generated programs include `hugetlb_vs_thp_test`, `subpage_prot`, `prot_sao`, `segv_errors`, `wild_bctr`, `large_vm_fork_separation`, `bad_accesses`, `exec_prot`, `pkey_exec_prot`, `pkey_siginfo`, `stack_expansion_signal`, `stack_expansion_ldst`, and `large_vm_gpr_corruption`.

## Control Flow
The parent `noarg` target delegates to `../`; normal kselftest flow includes `../../lib.mk` and `../flags.mk`, builds generated binaries, marks the shell stress script as a test program, and keeps `tlbie_test` as an extended binary.

## Dependencies
Depends on shared harness/utils, PowerPC flags, `tempfile`, and specific support libraries such as PMU lib or pkeys helpers depending on target.

## Integration Points
This is the build manifest for the PowerPC mm directory and controls which tests are run automatically versus built as extended tools.

## Risks
Runtime requirements vary sharply: pkeys, huge pages, debugfs, large address spaces, and CPU features can be absent. Makefile dependency drift can leave tests linking without needed support files.

## Test/Build Signals
Successful directory build creates the listed generated programs and `tempfile`; runtime signals are per-test harness results plus `stress_code_patching.sh` skip/pass behavior.
