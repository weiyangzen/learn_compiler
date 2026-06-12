# Research: sources/linux/tools/testing/selftests/bpf/verifier/basic.c

## Purpose
This file contains the minimal verifier rejection tests for program structure and return-register readiness. It checks that an empty instruction stream, an exit without initialized `r0`, and a program without an exit are all rejected.

## Important APIs/Data Structures
The file uses a tiny set of instruction macros: `BPF_EXIT_INSN` and `BPF_ALU64_REG(BPF_MOV, ...)`. Test metadata consists of `.errstr` and `.result = REJECT`.

## Control Flow
There is almost no runtime control flow. The verifier should reject the empty program because the last instruction is missing, reject the lone exit because `r0` is unreadable, and reject the single move because it is not followed by an exit.

## Dependencies
The cases depend on verifier structural validation and register-read tracking for the return register.

## Integration Points
These are baseline tests for the entire verifier suite. They confirm that the harness catches foundational load-time constraints before more specialized tests are considered meaningful.

## Risks
The cases are intentionally diagnostic-string-sensitive. If verifier error wording changes, behavior can remain correct while the test expectation needs adjustment.

## Test/Build Signals
Expected signals are rejections with `last insn is not an exit or jmp`, `R0 !read_ok`, and `not an exit`.
