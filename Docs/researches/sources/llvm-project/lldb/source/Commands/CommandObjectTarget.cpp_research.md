# Research: sources/llvm-project/lldb/source/Commands/CommandObjectTarget.cpp

## Purpose

`CommandObjectTarget.cpp` implements LLDB's `target` command tree. It supplies the root `CommandObjectMultiwordTarget` constructor and all file-local command objects for creating, selecting, deleting, inspecting, and mutating debugger targets; querying globals; managing modules and symbol files; adding stop hooks and target hooks; dumping internal target state; and registering scripted frame providers.

## Important APIs/Data Structures

- `CommandObjectMultiwordTarget` registers the public `target` subcommands: `create`, `delete`, `dump`, `frame-provider`, `list`, `select`, `show-launch-environment`, `stop-hook`, `hook`, `modules`, `symbols`, and `variable`.
- `CommandObjectParsed` subclasses implement each leaf command through `DoExecute(Args &, CommandReturnObject &)`, using `CommandReturnObject` for diagnostics, output, and return status.
- `OptionGroupOptions` and option group helpers such as `OptionGroupArchitecture`, `OptionGroupPlatform`, `OptionGroupFile`, `OptionGroupUUID`, `OptionGroupBoolean`, `OptionGroupVariable`, `OptionGroupValueObjectDisplay`, and `OptionGroupPythonClassWithDict` define command-line parsing state.
- `TargetList`, `TargetSP`, `Target`, `ProcessSP`, `Process`, `Thread`, `StackFrame`, `ModuleList`, `ModuleSP`, `ModuleSpec`, `ObjectFile`, `SymbolFile`, `SectionList`, `SymbolContext`, `SymbolContextList`, `VariableList`, and `ValueObjectSP` are the primary LLDB model objects touched by these commands.
- Helper functions such as `DumpTargetInfo`, `DumpTargetList`, `FindModulesByName`, `DumpModuleObjfileHeaders`, `DumpModuleSymtab`, `DumpModuleSections`, `DumpModuleSymbolFile`, `DumpCompileUnitLineTable`, `DumpAddress`, and the `Lookup*InModule` helpers centralize output formatting and lookup behavior.
- Nested option classes under commands such as `target modules list`, `target modules lookup`, `target modules show-unwind`, stop-hook commands, and hook commands hold parsed command state and map generated `CommandOptions.inc` definitions to strongly typed fields.

## Control Flow

The root constructor builds the command hierarchy by instantiating private command classes and passing them to `LoadSubCommand`. Multiword commands repeat the same pattern: `target modules` registers `add`, `load`, `dump`, `list`, `lookup`, `search-paths`, and `show-unwind`; `target modules dump` registers object-file, symbol-table, section, AST, symbol-file, line-table, PCM, and separate-debug-info dumpers; `target stop-hook`, `target hook`, `target dump`, and `target frame-provider` register their own leaf commands.

`target create` validates core and symbol paths, asks the debugger's `TargetList` to create a `Target`, applies optional labels, resolves local and remote executable paths through the target platform, wires symbol and platform file specs onto the executable module, and optionally creates a process from a core file and calls `LoadCore`. A `scope_exit` cleanup deletes a partially created target unless command execution reaches a successful path.

Basic target commands operate on `Debugger::GetTargetList()`: `list` formats every target, `select` accepts an index or label and updates the selected target, and `delete` deletes explicit indexes, the selected target, or all targets, then optionally prunes orphaned shared modules. `show-launch-environment` reads `Target::GetEnvironment()`, sorts entries, and prints the launch environment that settings would produce.

`target variable` searches global variables by explicit names or regexes, or enumerates globals from compile units and modules selected by `--file` and `--shlib`. It creates `ValueObjectVariable` instances, applies display and format options, appends value objects to the command result, and prints scope/declaration/value details.

Module search-path commands mutate or query `Target::GetImageSearchPathList()`. Module dump commands select all target images or modules matching user arguments, then call lower-level dumping APIs on `ObjectFile`, `Symtab`, `SectionList`, `SymbolFile`, line tables, Clang AST dumping, Clang PCM module-info actions, or separate debug-info structured data.

`target modules add` creates target modules from file paths or downloaded UUID matches. `target modules load` resolves a unique module by file or UUID, sets section load addresses by explicit section/address pairs or slide, notifies `ModulesDidLoad`, optionally writes loadable object-file data into the process, and can set the selected thread PC to the object entry point. `target modules list` formats modules from the target or global module list, with selectable columns for UUID, architecture, paths, header/load addresses, slide, refcount/cache state, symbol file, modification time, and pointer. `target modules lookup` dispatches address, symbol, file/line, function, function-or-symbol, or type lookups across current or named modules. `target modules show-unwind` resolves a function or address in a paused process and prints the available unwind plans from `FuncUnwinders` and the process ABI.

`target symbols add` locates and associates separate debug symbol files with existing modules. It supports direct paths, UUID downloads, module-name downloads, current-frame downloads, and current-stack downloads; successful additions call `Target::SymbolsDidLoad`, load scripting resources, and flush the process when needed.

Stop-hook and target-hook commands create, configure, list, enable, disable, delete, and modify hook objects owned by `Target`. Stop hooks can be command-based, interactive multiline command-based, or Python-class-based, with symbol-context and thread filters. Target hooks can be command-based or scripted and are triggered by module load/unload or process stop events; `target hook modify` edits trigger masks only on command-based hooks.

Debug-oriented commands under `target dump` dump scratch type systems and the section load list. `target frame-provider` commands register, clear, list, and remove scripted frame provider descriptors, building `ScriptedMetadata`, a scripted frame-provider interface, and target-owned descriptors.

## Dependencies

This file depends heavily on LLDB core, interpreter, symbol, target, utility, value-object, and data formatter headers. It also uses generated option tables from repeated `#define LLDB_OPTIONS_*` plus `#include "CommandOptions.inc"` blocks. Clang frontend and serialization APIs are used for `target modules dump pcm-info`. LLVM utilities provide `StringRef`, `scope_exit`, filesystem helpers, formatting, and integer parsing.

Runtime behavior depends on `Debugger`, `CommandInterpreter`, `TargetList`, platform file-transfer services, the global/shared module cache, object and symbol file plugins, script interpreter support, process/thread/register APIs, ABI unwind-plan creation, and command completion callbacks for modules and source files.

## Integration Points

The file is the implementation behind the public declaration in `CommandObjectTarget.h`; the command interpreter integrates it by constructing `CommandObjectMultiwordTarget`. It interacts with the debugger's target list for target lifecycle, with targets for image/module lists, environment settings, section load lists, symbols, hooks, and scripted frame-provider descriptors, and with processes for core loading, object-file memory writes, flushing, PC updates, and unwind inspection.

Module and symbol commands integrate with `PluginManager::DownloadObjectAndSymbolFile`, `ModuleList::FindSharedModules`, object-file module-spec extraction, platform symbol resolution, and scripting-resource loading. Lookup and dump commands bridge user command output to symbol tables, compile units, line tables, type systems, Clang ASTs, and structured separate-debug-info metadata. Hook and frame-provider commands bridge the command-line layer to LLDB's scripting extension points.

## Risks

Many commands assume a valid selected target or paused process via command flags, but several paths still assert after `GetTarget()` or fall back to the dummy target; changes must preserve those command flag contracts. Module matching by basename, full path, UUID, and global-module fallback can produce ambiguous results, so error paths for multiple matches are important user-facing behavior.

Remote-file handling in `target create` mixes local filesystem resolution, platform existence checks, upload/download, and process launch metadata; path resolution changes can affect remote debugging. Module load-address changes and object-file writes can stale process state unless `ModulesDidLoad` and `Process::Flush()` are preserved. Symbol addition mutates module symbol-file specs and must roll back on failed validation to avoid leaving a bad symbol vendor path.

Several dump and lookup commands iterate potentially large module lists and use `INTERRUPT_REQUESTED`; removing those checks could make LLDB unresponsive. Stop-hook and target-hook commands allocate target-owned hook/filter objects and support interactive IO handlers; error paths must undo newly created hooks when scripted setup fails or multiline input is empty. The file also uses global module allocation locks and module-list locks, so future edits must keep lock scopes narrow and avoid lock-order surprises.

## Test/Build Signals

Build signals include compiling this translation unit with the generated `CommandOptions.inc` option tables and Clang frontend headers available. Focused runtime signals include LLDB command tests for `target create` with executables, core files, labels, symbols, dependent loading, and remote files; `target list/select/delete`; `target variable` by name, regex, compile unit, and shared library; module search-path add/insert/list/query/clear; module add/load/list/lookup/show-unwind/dump variants; `target symbols add` by path, UUID, frame, and stack; stop-hook and hook add/list/enable/disable/delete/modify; target dump commands; and scripted frame-provider register/list/remove/clear.

Regression tests should cover failure modes as well as successes: invalid paths, invalid indexes, ambiguous module matches, missing target/process states, non-stopped processes for unwind/symbol-stack operations, missing symbol files, malformed line/address/trigger arguments, unsupported hook modifications on scripted hooks, and interruptible long module dump loops.
