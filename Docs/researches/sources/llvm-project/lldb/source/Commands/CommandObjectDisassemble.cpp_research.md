# Research: sources/llvm-project/lldb/source/Commands/CommandObjectDisassemble.cpp

## Purpose
This file implements LLDB's `disassemble` command. It selects address ranges from command options or the current execution context, finds an appropriate disassembler plugin, and prints assembly with optional source, byte, control-flow, raw, and variable-annotation output.

## Important APIs/Data Structures
`CommandObjectDisassemble::CommandOptions` stores mode and formatting state: mixed source, context lines, instruction count, bytes, control-flow kind, start/end addresses, function name, current function, PC mode, current line mode, disassembler plugin/flavor/CPU/features, architecture, symbol-containing address, force flag, and variable annotations. The command uses `AddressRange`, `ArchSpec`, `Disassembler`, `Target`, `Module`, `SymbolContext`, `Function`, `Symbol`, `StackFrame`, and `SectionLoadList`.

## Control Flow
Option parsing fills command state and marks whether the user specified a location. If no location was specified, `OptionParsingFinished` defaults to the current function. `DoExecute` validates or defaults the architecture, resolves a `Disassembler` plugin, rejects positional arguments, builds disassembler option flags, resolves ranges through `GetRangesForSelectedMode`, and calls `Disassembler::Disassemble` for each range.

Range helpers implement the location modes. `GetContainingAddressRanges` resolves a load or file address and finds containing function/symbol ranges. `GetCurrentFunctionRanges` uses the selected frame's function or symbol, falling back to bytes at the frame PC. `GetCurrentLineRanges` uses the current line entry or falls back to PC mode. `GetNameRanges` searches target images by function name and gathers block/function/symbol ranges. `GetPCRanges` disassembles a default instruction count at the selected PC. `GetStartEndAddressRanges` builds an explicit address range and rejects reversed endpoints. `CheckRangeSize` blocks very large implicit ranges unless an instruction count, explicit bounds, or `--force` was supplied.

## Dependencies
The file depends on target architecture settings, disassembler plugin discovery, symbol resolution, stack-frame state, generated option definitions, and debugger settings such as stop-disassembly maximum size.

## Integration Points
The command integrates with the target image list for name and file-address lookup, process section load state for load-address lookup, the selected execution context for current frame/line/PC modes, and the disassembler plugin registry for actual instruction decoding.

## Risks
Range selection changes can alter safety behavior for huge functions. Some modes require a stopped process and selected frame; error messages distinguish launched/stopped and no-process cases. Flavor validation is architecture-specific and currently limited to x86/x86_64 option acceptance. Mixed source output implicitly sets a context line default, so option interactions can affect output size.

## Test/Build Signals
Tests should cover current-function defaulting, `--pc`, `--line`, `--name`, explicit start/end, containing-address lookup with loaded and unloaded sections, huge-range rejection and `--force`, invalid architecture/plugin/flavor handling, and rejection of positional arguments. Build depends on `LLDB_OPTIONS_disassemble` generating options matching the short option switch.
