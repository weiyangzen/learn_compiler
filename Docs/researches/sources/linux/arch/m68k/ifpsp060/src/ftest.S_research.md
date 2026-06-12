# Research: sources/linux/arch/m68k/ifpsp060/src/ftest.S

## Purpose
`ftest.S` is a self-checking Motorola 68060 FPSP validation harness. It exposes three branch-table entry points at `TESTTOP` that let an external environment run different test groups: `_060TESTS_` for general FPSP behavior, `_060TESTS_unimp` for unimplemented floating-point instructions, and `_060TESTS_enable` for enabled exception behavior. Each group prints a banner, runs a sequence of focused assembly test cases, and returns pass/fail status through `%d0` and `%d1`.

## Important APIs/data structures
- Entry table at `TESTTOP`: indirect integration surface for external callers, with slots for `_060TESTS_`, `_060TESTS_unimp`, `_060TESTS_enable`, and callout-backed print helpers.
- Stack-frame layout constants such as `SREGS`, `IREGS`, `IFPREGS`, `SFPREGS`, `IFPCREGS`, `SFPCREGS`, `ICCR`, `SCCR`, `TESTCTR`, and `DATA`: these define a 384-byte local frame used to snapshot initial and final integer/FPU state and scratch operand storage.
- Test runners: groups like `unimp_*`, `effadd_*`, `ovfl_*`, `unfl_*`, `inex_*`, `snan_*`, `operr_*`, `dz_*`, and `unsupp_*` each encode one scenario and expected post-instruction machine state.
- Verification helpers: `chkregs` compares saved integer registers plus condition codes; `chkfpregs` compares FPU data registers and control registers; `error` maps a mismatch to the current test number.
- Baseline tables: `DEF_REGS`, `DEF_FPREGS`, and `DEF_FPCREGS` define canonical reset state loaded before each scenario.
- Output callouts: `_print_str` and `_print_num` use offsets from `TESTTOP-0x80` to jump through externally supplied print handlers.

## Control flow
Each public entry creates a fixed-size frame with `link %a6,&-384`, saves integer and FP registers onto the runtime stack, prints a start string, then iterates through named test families. Before each family it clears `TESTCTR`, prints a label, branches to the concrete test routine, and then calls `chk_test`, which interprets `%d0 == 0` as pass and `%d0 != 0` as failure. On failure it prints `%d1` as the failing subtest number.

Each subtest follows a common pattern:
1. Increment `TESTCTR`.
2. Load default integer and FP register baselines from `DEF_*`.
3. Save the initial machine state into the frame (`IREGS`, `IFPREGS`, `IFPCREGS`, `ICCR`).
4. Materialize operands in `DATA` or registers.
5. Execute one FP instruction at a labeled `*_pc` site.
6. Save resulting state into `SREGS`, `SFPREGS`, `SFPCREGS`, and `SCCR`.
7. Patch the expected-state buffers with scenario-specific expected FP register values, FP status/control bits, program counter, or integer register updates.
8. Call `chkregs` and `chkfpregs`; if either mismatches, branch to `error`.

The top-level runners restore the caller’s saved integer and FP register sets before returning. Success leaves `%d0 = 0`; failure sets `%d0 = 1` and `%d1 = TESTCTR`.

## Dependencies
- External print functions are mandatory. `_print_str` and `_print_num` are only trampolines; real implementations must be installed in the branch table area immediately before `TESTTOP`.
- The file assumes Motorola 68k assembler support for FPU instructions such as `fsin.x`, `ftan.x`, `fmovcr.x`, `fsgt`, `fdbgt.w`, `ftpgt.l`, `fmul.x`, and condition-code moves.
- The test semantics rely on a working 68060 FPSP environment or emulator that routes unsupported/exceptional FP behavior as expected.

## Integration points
- The branch table layout makes this file linkable as a standalone diagnostic package. Callers branch to one of the three public entries rather than calling internal labels directly.
- The output subsystem is intentionally decoupled: host firmware, monitor code, or kernel test scaffolding can supply the actual string/number emitters through the reserved vector slots.
- The `*_pc` labels are part of the expected-state model because expected FPIAR values are compared against those exact addresses.

## Risks
- The harness is extremely state-sensitive. Any assembler, emulator, or runtime that changes instruction encoding, register-save order, or FPIAR semantics can trigger false failures.
- `TESTCTR` is the only failure identifier, so inserting or reordering subtests changes externally observed failure numbering.
- The file hardcodes expected FP bit patterns and status register values; these assumptions may not hold across non-Motorola-compatible FPSP implementations.
- Because the comparison logic snapshots raw register images, even benign environmental differences such as condition-code side effects or NaN encoding conventions can fail the tests.

## Test/build signals
- Built-in pass/fail signaling is explicit: `chk_test` prints `passed` or prints the failing test number followed by `failed`.
- Coverage spans unimplemented instructions, effective-address corner cases, enabled exceptions, and non-maskable overflow/underflow behavior, which indicates this file is intended as a post-build or bring-up validation artifact rather than production runtime logic.
- There are no local build directives beyond assembler syntax, but the presence of printer callouts and self-verification helpers suggests a manual or scripted diagnostic execution path after assembling/linking the FPSP package.
