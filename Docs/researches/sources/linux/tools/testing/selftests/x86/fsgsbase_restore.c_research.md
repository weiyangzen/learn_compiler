# Research: sources/linux/tools/testing/selftests/x86/fsgsbase_restore.c

## Purpose
This test verifies that a traced task's FS/GS segment base setup survives ptrace register redirection and restoration.

## Important APIs/Data Structures
It defines `EXPECTED_VALUE`, architecture-specific `SEG` selection (`%gs` on x86_64, `%fs` on 32-bit), an external `dereference_seg_base()` assembly helper, and setup routines for segment state.

## Control Flow
`main()` initializes a segment whose base points to `EXPECTED_VALUE`, verifies it, forks a tracee, waits for `SIGSTOP`, saves registers with `PTRACE_GETREGS`, redirects execution to `tracee_zap_segment()`, resumes until another stop, restores saved registers, detaches, and checks that the child still dereferences the correct segment base.

## Dependencies
It depends on ptrace, segment setup APIs (`arch_prctl`, LDT/GDT mechanisms depending on architecture), and the matching clang helper assembly file.

## Integration Points
The x86 Makefile links `clang_helpers_64.S` for the 64-bit target and `clang_helpers_32.S` for the 32-bit target.

## Risks
Ptrace register layout and segment-base restoration are architecture-specific. The child can crash if the restored segment state is incomplete.

## Test/Build Signals
The test prints segment values, tracee transitions, and `[OK]`/`[FAIL]` checks. Child signal termination or wrong dereferenced value indicates failure.
