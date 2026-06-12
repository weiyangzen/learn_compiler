# Research: sources/linux/tools/testing/selftests/powerpc/pmu/ebb/cycles_test.c

## Purpose
Basic EBB test using a cycles event to verify handler setup, event enablement, and counter accounting.

## Important APIs/Data Structures
Defines `cycles()` and `main()` using the shared EBB helper API.

## Control Flow
The test initializes a cycles event for EBB, installs the standard handler, runs a busy workload, disables the event, and checks that EBB counts/cycle counts are plausible.

## Dependencies
Includes `ebb.h`, stdio, and stdlib; links with EBB support and busy-loop assembly.

## Integration Points
Acts as a foundational smoke test for the EBB suite before more specialized scenarios.

## Risks
Cycle counts are inherently variable. The test depends on EBB support and perf event availability.

## Test/Build Signals
Pass means a cycles event generated EBBs and shared EBB state passed consistency checks.
