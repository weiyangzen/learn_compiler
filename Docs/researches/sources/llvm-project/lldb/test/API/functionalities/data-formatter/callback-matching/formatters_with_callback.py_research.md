# Research: sources/llvm-project/lldb/test/API/functionalities/data-formatter/callback-matching/formatters_with_callback.py

## Purpose
- This file provides Python callback/provider support code consumed by the adjacent LLDB data formatter behavior tests.
- It is part of work item `group_006159` and was reviewed only as an allowed source file, not by scanning the wider project.

## Important APIs/data structures
- Classes: `SynthProvider`.
- Module functions: `derives_from_base(sbtype, internal_dict)`, `register_formatters(debugger)`.
- Methods under test/support: `SynthProvider.__init__`, `SynthProvider.num_children`, `SynthProvider.get_child_index`, `SynthProvider.get_child_at_index`.
- LLDB-facing imports: `lldb`.
- Key LLDB APIs/helpers referenced: `lldb.SBTypeNameSpecifier`, `lldb.SBTypeSummary`, `lldb.SBTypeSynthetic`, `lldb.eFormatterMatchCallback`.

## Control Flow
- The file is callback/provider code: LLDB instantiates the class or calls the function, then invokes methods such as `update`, `num_children`, `get_child_at_index`, `should_stop`, or a breakpoint callback based on the registered role.

## Dependencies
- LLDB Python module and SB API; local formatter/provider Python modules.

## Integration Points
- Located with related fixtures in `sources/llvm-project/lldb/test/API/functionalities/data-formatter/callback-matching`; adjacent LLDB API tests build, import, or execute it by relative path.
- Integrated by `command script import`/formatter registration commands from the adjacent tests.

## Risks
- risk is mainly drift between fixture values and expected LLDB textual output.

## test/build signals
- No direct build/test runner signal beyond being imported by an adjacent test..
