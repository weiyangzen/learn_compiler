# Research: sources/llvm-project/lldb/source/Commands/CommandObjectDisassemble.h

## Purpose
This header declares `CommandObjectDisassemble`, the parsed command object behind LLDB's `disassemble` command, along with its option state and range-selection helper interface.

## Important APIs/Data Structures
The nested `CommandOptions` class derives from `Options` and owns all user-selectable disassembly state. It provides `SetOptionValue`, `OptionParsingStarting`, `OptionParsingFinished`, `GetDefinitions`, and helper accessors that convert `"default"` or empty plugin/flavor/CPU/features strings to `nullptr`.

The command exposes protected helpers returning `llvm::Expected<std::vector<AddressRange>>`: `GetRangesForSelectedMode`, `GetContainingAddressRanges`, `GetCurrentFunctionRanges`, `GetCurrentLineRanges`, `GetNameRanges`, `GetPCRanges`, `GetStartEndAddressRanges`, and `CheckRangeSize`.

## Control Flow
The header defines the dispatch shape but not the behavior. Parsing populates `m_options`; `DoExecute` consumes it and calls the range helpers before invoking the disassembler. `GetOptions` returns the nested option object.

## Dependencies
The header includes `CommandObject.h`, `Options.h`, and `ArchSpec.h`. It references `AddressRange`, `CommandReturnObject`, `ExecutionContext`, and LLVM `Expected`, which are made available through LLDB headers and forward declarations.

## Integration Points
Consumers instantiate this command for the top-level `disassemble` command. Tests or subclasses can inspect the protected helper design to understand how location modes are separated from the command's final disassembler invocation.

## Risks
`CommandOptions` stores raw booleans and address values that are reset manually in `OptionParsingStarting`; new fields must be reset consistently. The helper accessors return pointers into member strings, so those pointers are valid only while the command options object is alive and unchanged.

## Test/Build Signals
Build confirms the helper declarations match the `.cpp` definitions. Runtime tests should verify option parsing defaults, especially that no explicit location selects the current function and that default plugin/flavor/CPU/features strings are treated as unspecified.
