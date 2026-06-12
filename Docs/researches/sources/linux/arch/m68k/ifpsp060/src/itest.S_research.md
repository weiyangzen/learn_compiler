# Research: sources/linux/arch/m68k/ifpsp060/src/itest.S

## Purpose
This file is a hand-written Motorola 68060 instruction-validation harness focused on instructions that were historically problematic or specially handled by the 68060 integer software package. The top-level `_060TESTS_` routine runs grouped subtests for 64-bit multiply (`mulu.l`/`muls.l`), 64-bit divide (`divu.l`/`divs.l`), `cmp2`/`chk2`, `movep`, `ea`, `cas`, and `cas2`, printing a banner and per-group pass/fail status. The routine is structured as a diagnostic entry point rather than a reusable library module.

## Important APIs/data structures
- `_060TESTS_`: main entry that allocates a 160-byte stack frame, preserves registers with `movm.l`, prints the start banner, dispatches each test family, and returns to its caller.
- `chk_test`: shared post-group status handler. It examines `%d0` from the just-finished group routine, prints `"passed"` when zero, or prints the failing test number in `%d1` followed by `" failed"` when nonzero.
- Per-group entry points: `mulul_0`, `divul_0`, `cmp2_1`, `movp_0`, `ea_0`, `cas0`, and `cas20`. Each family chains through numbered labels and returns `%d0 = 0` on success and `%d1 = TESTCTR` on completion or on first failure path.
- Frame-local scratch layout rooted at `%a6`:
  - `SREGS = -64`, `IREGS = -128`: saved snapshots of post-execution and expected register files.
  - `SCCR = -130`, `ICCR = -132`: saved and expected condition-code register values.
  - `TESTCTR = -136`: monotonically incremented subtest counter used for failure reporting.
  - `EAMEM = -140`, `EASTORE = -144`, `DATA = -160`: temporary memory regions used by effective-address and instruction operand tests.
- `DEF_REGS(%pc)`: external/default register image loaded before almost every subtest with `movm.l`.
- External helper routines and symbols used as an API contract:
  - `_print_str` and `_print_num` for textual diagnostics.
  - `chkregs` for comparing saved actual state against expected state.
  - `error` for immediate failure exit from any mismatching subtest.

## Control flow
- `TESTTOP` branches directly to `_060TESTS_`.
- `_060TESTS_` establishes the frame, saves caller state, prints `"Testing 68060 ISP started:\n"`, then runs each test family in sequence:
  - clear `TESTCTR`
  - print a family label
  - call the family routine
  - call `chk_test`
- Each family routine is a linear chain of numbered subtests. A typical subtest does:
  - increment `TESTCTR`
  - restore baseline registers from `DEF_REGS`
  - seed input registers and memory
  - write expected CCR to `ICCR` and initialize live `%cc`
  - snapshot expected input registers to `IREGS`
  - execute the instruction under test
  - snapshot live `%cc` to `SCCR` and live registers to `SREGS`
  - patch specific `IREGS` slots with expected result values when outputs differ from the baseline
  - optionally inspect memory side effects directly
  - call `chkregs`; branch to `error` if `%d0 != 0`
- On full success, a family copies `TESTCTR` to `%d1`, clears `%d0`, and returns. On failure, the code branches to external `error`, so the harness assumes that routine preserves enough context for diagnosis.
- Coverage patterns by family:
  - `mulul_*`: verifies unsigned and signed 64-bit multiply forms, including destination overlap cases and flag outcomes.
  - `divul_*`: verifies unsigned and signed 64-bit divide forms, quotient/remainder placement, overflow/flag behavior, and register overlap; `divul_0` also contains a fully commented-out scenario, indicating intentionally disabled coverage.
  - `movp_*`: checks word/long `movep` loads and stores across aligned, positively displaced, and negatively displaced effective addresses, with explicit byte-lane verification in memory.
  - `cas*`: checks success and failure cases for `cas.w`, `cas.l`, `cas2.w`, and `cas2.l`, including unaligned-looking offsets and condition-code outcomes.
  - `cmp2_*`: exercises signed and unsigned `cmp2`/`chk2` on byte/word/long operands with both data and address registers and boundary-sensitive values.
  - `ea_0`: invoked by the top-level harness and uses `EAMEM`, though its body is outside the visible excerpt; the integration pattern shows it follows the same save/execute/compare convention.

## Dependencies
- Assembler support for Motorola 68k syntax and directives such as `set`, `string`, `align`, `link`, `unlk`, `movm.l`, and 68060-era instructions like `cas2`, `cmp2`, and long-word multiply/divide forms.
- External symbols not defined in this file:
  - `_print_str`
  - `_print_num`
  - `chkregs`
  - `error`
  - `DEF_REGS`
  - `ea_0`
- Implicit dependency on a runtime environment where executing these instructions is meaningful, likely either real 68060 hardware, a cycle-accurate simulator, or a trap/emulation layer under the larger ISP package.

## Integration points
- `_060TESTS_` is the file’s main integration surface. A higher-level test launcher can jump to `TESTTOP` or call `_060TESTS_` and expect diagnostic printing plus a clean `rts`.
- The report/diagnostic contract is split:
  - group-level success/failure text is emitted locally through `_print_str`
  - exact register-state comparison semantics are delegated to `chkregs`
  - fatal mismatch handling is delegated to `error`
- `DEF_REGS` must match the register save/restore layout assumed by `movm.l ...,&0x3fff` and `movm.l &0x7fff,...`; otherwise expected-state comparisons will be meaningless.
- The stack-frame offsets are part of the local ABI between this file and `chkregs`/`error`, because the helpers must interpret `IREGS`, `SREGS`, `ICCR`, `SCCR`, and `TESTCTR` consistently.

## Risks
- The file is tightly coupled to register-save mask ordering and exact stack offsets. Any mismatch with the helper routines or assembler interpretation will silently corrupt expected-vs-actual comparisons.
- Several tests intentionally use odd offsets such as `DATA+0x1` and `DATA+0x5`. If the surrounding environment does not permit or correctly emulate those accesses, failures may reflect platform behavior rather than instruction semantics.
- `divul_0` contains a commented-out test block, which is a signal of incomplete or intentionally suppressed coverage, likely around a problematic divide case.
- Failure handling is opaque because `error` is external. If `error` does not preserve `%d1`/`TESTCTR` or emit enough context, diagnosis from a failing subtest may be difficult.
- The harness assumes deterministic condition-code behavior for nuanced instructions (`cas`, `cas2`, `cmp2`, `chk2`, long multiply/divide). Porting to a different assembler, emulator, or partially compatible core risks false positives.
- There is no local isolation between subtests beyond reloading `DEF_REGS` and clearing selected memory bytes/words. Hidden state outside the explicitly reset fields could leak across tests.

## Test/build signals
- Strong signals that this is a test artifact:
  - the start banner string `"Testing 68060 ISP started:\n"`
  - per-family labels such as `"\t64-bit multiply..."` and `"\tcas2..."`
  - `chk_test` printing `"passed"` or `" failed"`
  - `TESTCTR`-based numbering of subtests
- Build signals:
  - requires an m68k-capable assembler accepting Motorola syntax, not generic GNU AT&T syntax
  - requires support for 68020+ / 68060-specific instructions and encodings
  - likely built as part of the `ifpsp060` software package test corpus rather than the normal kernel fast path
- Validation signals:
  - success path returns from each family with `%d0 = 0`
  - any `chkregs` mismatch or explicit memory comparison failure branches to `error`
  - direct memory assertions are embedded in `movp`, `cas`, and `cas2` tests in addition to register-file comparison
