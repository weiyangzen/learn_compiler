# Research: sources/llvm-project/lldb/tools/lldb-dap/extension/syntaxes/disassembly.json

## Purpose
Provides a TextMate grammar for LLDB disassembly buffers used by the VS Code extension's `lldb.disassembly` language.

## Important APIs/Data Structures
The grammar defines `name`, `scopeName: source.disassembly`, a UUID, and regex `patterns` for x86 instruction lines, ARM/ARM64 instruction lines, numeric constants, x86/ARM/ARM64 registers, and semicolon comments. Captures map addresses to `constant.numeric` and opcodes to `keyword.opcode`.

## Control Flow
VS Code applies this grammar to files/language documents registered as `lldb.disassembly`. Regex patterns run in order to assign scopes used by editor themes. Instruction line patterns match architecture-specific sample formats before generic numeric/register/comment scopes apply.

## Dependencies
Depends only on VS Code/TextMate grammar support and is referenced by `package.json` under `contributes.grammars`.

## Integration Points
The grammar is part of the extension user experience for disassembly and breakpointable disassembly files. It must match the disassembly output format produced by LLDB DAP and any test fixture formats stored near the syntax directory.

## Risks
The ARM and ARM64 instruction regexes include literal library names (`libIGL.so`, `liblog.so`), so highlighting may fail for other module names. Regexes are intentionally broad in places and may over-highlight tokens that look like registers or constants in comments/operands.

## Test/Build Signals
Signals are extension packaging and manual/editor syntax checks. JSON validity is covered by normal packaging; behavior is best checked by opening `.disasm` samples or running VS Code extension tests that inspect grammar scopes if present.
