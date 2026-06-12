# Research: sources/linux/tools/perf/arch/x86/tests/gen-insn-x86-dat.awk

## Purpose
- Converts objdump output from the x86 instruction decoder source into C data tables for perf's instruction decoder tests.

## Important APIs/Data Structures
- `BEGIN` prints a generated-file banner.
- `/ Start here /` and `/ Stop here /` delimit the objdump region to convert.
- Instruction-address lines emit byte arrays, length, relative-branch flag, expected op/branch strings, and disassembly text.
- `/ Expecting: /` captures the expected instruction classification metadata for the next emitted line.

## Control Flow
- The script toggles a `going` flag between markers.
- While enabled, it parses objdump hex byte fields until a non-byte token, escapes tabs, emits one C initializer, then resets expected metadata.
- Expectation lines update `op`, `branch`, and `rel` values consumed by the next instruction initializer.

## Dependencies
- Depends on objdump disassembly formatting produced by `gen-insn-x86-dat.sh`.
- Requires awk with standard string, regex, and field-processing behavior.

## Integration Points
- Run by `gen-insn-x86-dat.sh` to produce `insn-x86-dat-32.c` and `insn-x86-dat-64.c` test inputs.
- Feeds the optional x86 instruction decoder perf tests.

## Risks
- Objdump format changes can break parsing or produce malformed C initializers.
- Expectation state is single-entry; missing or reordered comments can attach the wrong expected result.

## Test/Build Signals
- Build signal is generated C data compiling into the x86 instruction decoder test.
- Regeneration signal is `gen-insn-x86-dat.sh` completing and `git diff` showing expected data updates.
