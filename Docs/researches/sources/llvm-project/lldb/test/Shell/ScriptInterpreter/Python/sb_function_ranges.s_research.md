# Research: sources/llvm-project/lldb/test/Shell/ScriptInterpreter/Python/sb_function_ranges.s

## Purpose
This shell test validates LLDB Python APIs for functions with non-contiguous address ranges, especially `SBFunction.GetRanges()` and `SBBlock.GetRangeIndexForBlockAddress`.

## Important APIs/Data Structures
The file uses `split-file` to create `script.py` and `input.s`. The Python script uses `target.FindFunctions`, `ctx.function`, `fn.GetRanges()`, `fn.GetInstructions(target)`, `fn.addr.section`, and `fn.block.GetRangeIndexForBlockAddress`. The assembly manually defines x86 code and DWARF v5 range lists.

## Control Flow
Lit builds an object with `llvm-mc`, runs LLDB, imports the Python script, and FileCheck verifies output. The hand-written function `foo` is split into multiple code regions around `bar`; the script prints instructions and probes several offsets for range membership.

## Dependencies
It requires x86, `split-file`, `llvm-mc`, LLDB Python support, and FileCheck. The debug info depends on DWARF v5 `.debug_rnglists` encodings.

## Integration Points
The test bridges low-level DWARF range parsing and high-level SB API exposure. It is particularly tied to LLDB's representation of discontiguous functions and block range indexing.

## Risks
Instruction formatting or range ordering changes can break FileCheck without a semantic regression. The manual DWARF must stay consistent with symbol labels and section offsets.

## Test and Build Signals
Passing output shows one `foo` function, two displayed ranges, expected disassembly, and range indices where offsets inside gaps return `ffffffff`.
