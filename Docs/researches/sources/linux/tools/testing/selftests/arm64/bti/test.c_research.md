# Research: sources/linux/tools/testing/selftests/arm64/bti/test.c

## Purpose
This is the freestanding BTI test driver. It emits TAP, detects BTI support, installs SIGILL handling, and verifies expected branch target exceptions for combinations of branch instructions and target landing pads.

## Important APIs/Data Structures
It uses counters for pass/fail/skip, current test/trampoline names, SIGILL expectation flags, `HWCAP_PACA`, `HWCAP2_BTI`, `PSR_BTYPE_MASK`, trampoline and target prototypes from `btitest.h`, and signal helpers.

## Control Flow
`start()` parses auxv from the initial stack, reports hardware and binary BTI state, installs a SIGILL handler, then runs six target functions against three trampolines each. The handler reports expected SIGILL, clears BTYPE in the signal context, and lets execution resume. Unexpected SIGILL exits immediately.

## Dependencies
It depends on local freestanding runtime helpers, Linux auxv/signal/ucontext definitions, BTI assembly stubs, and kernel BTI enforcement.

## Integration Points
Linked into both BTI and non-BTI binaries. Build-time `BTI` controls whether expected SIGILLs are active when hardware supports BTI.

## Risks
Manual auxv parsing and signal-context manipulation are ABI-sensitive. Expected outcomes depend jointly on binary properties, hardware support, and target/trampoline BTI hints.

## Test/Build Signals
It prints TAP version 13 with 18 planned tests and a summary. Nonzero exit indicates at least one failed BTI expectation or unexpected SIGILL.
