# Research: sources/linux/tools/testing/selftests/powerpc/alignment/copy_first_unaligned.c

## Purpose
Verifies that an unaligned `copy_first` instruction sequence is handled correctly by the kernel alignment fixup path.

## Important APIs/Data Structures
Defines expected instruction encoding/mask, `signal_action_handler`, `setup_signal_handler`, and `test_copy_first_unaligned`; uses `PPC_INST_COPY_FIRST` from `instructions.h` and `test_harness` from `utils.h`.

## Control Flow
The test installs a signal handler, executes the target unaligned instruction sequence, and treats the resulting signal context as evidence that the correct instruction was trapped and advanced/handled as expected.

## Dependencies
Depends on PowerPC instruction definitions, POSIX signal handling, and the PowerPC selftest harness.

## Integration Points
Runs as one of the two alignment binaries built by the directory Makefile.

## Risks
Correctness hinges on decoding the trapped instruction from signal context with the right mask. CPU/kernel combinations without the instruction or handler support may fail or skip differently.

## Test/Build Signals
Build success requires PowerPC inline assembly support. Runtime success is the harness reporting `copy_first_unaligned` passed.
