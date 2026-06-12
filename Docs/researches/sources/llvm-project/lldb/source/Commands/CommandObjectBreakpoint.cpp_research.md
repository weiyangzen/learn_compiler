# Research: sources/llvm-project/lldb/source/Commands/CommandObjectBreakpoint.cpp

## Purpose

`CommandObjectBreakpoint.cpp` implements LLDB's top-level `breakpoint` command tree and most breakpoint subcommands other than the nested `breakpoint command` action manager. It translates CLI options and arguments into target breakpoint operations: creation by address, exception, source file/line, function name, source pattern, or scripted resolver; legacy unified `breakpoint set`; mutation, enable/disable, list, clear, delete; breakpoint name management; JSON read/write persistence; and scripted breakpoint resolver overrides.

The file is the command-layer adapter between `CommandInterpreter` parsing and `Target`/`Breakpoint` state. It owns user-facing validation, default source-file inference, option grouping, result formatting, and ID/name resolution before delegating durable breakpoint behavior to LLDB's breakpoint and target classes.

## Important APIs/Data Structures

- `CommandObjectMultiwordBreakpoint` is the exported command object defined by the companion header. Its constructor registers the full subcommand tree: `list`, `enable`, `disable`, `clear`, `delete`, `set`, `add`, `command`, `modify`, `name`, `write`, `read`, and `override`.
- `CommandObjectMultiwordBreakpoint::VerifyBreakpointOrLocationIDs()` and `VerifyBreakpointIDs()` are shared validators for breakpoint ID arguments. Both forward to `VerifyIDs()`, which expands ranges and names through `BreakpointIDList::FindAndReplaceIDRanges()`, converts canonical references to `BreakpointID`, and verifies target breakpoint/location existence.
- `BreakpointOptionGroup` captures modifiable breakpoint options such as condition, one-shot, auto-continue, ignore count, enabled state, thread ID/thread spec, queue name, condition language, and inline command callbacks.
- `BreakpointNamesOptionGroup`, `BreakpointDummyOptionGroup`, `BreakpointNameOptionGroup`, and `BreakpointAccessOptionGroup` represent reusable CLI option groups for names, dummy-target selection, name-specific options, and name permissions.
- Creation command classes include `CommandObjectBreakpointAddAddress`, `AddException`, `AddFile`, `AddName`, `AddPattern`, `AddScripted`, grouped by `CommandObjectBreakpointAdd`, plus the older `CommandObjectBreakpointSet` that multiplexes creation type based on options.
- Mutation and lifecycle classes include `CommandObjectBreakpointModify`, `Enable`, `Disable`, `List`, `Clear`, and `Delete`.
- Name and persistence classes include `CommandObjectBreakpointNameConfigure`, `NameAdd`, `NameDelete`, `NameList`, `CommandObjectBreakpointRead`, and `CommandObjectBreakpointWrite`.
- Override resolver classes include `CommandObjectBreakpointOverrideAdd`, `OverrideDelete`, `OverrideList`, grouped by `CommandObjectBreakpointOverride`.

## Control Flow

Command setup begins in `CommandObjectMultiwordBreakpoint` by constructing each concrete subcommand, setting canonical command names, and loading them into the multiword command object. Option definitions come from repeated `#define LLDB_OPTIONS_*` selections followed by `CommandOptions.inc`, so each command's parser sees the generated table matching that command family.

Breakpoint creation follows a common pattern. A command-specific `CommandOptions` class parses resolver-specific options; shared `BreakpointOptionGroup` and `BreakpointNamesOptionGroup` collect post-creation behavior and names; `BreakpointDummyOptionGroup` decides whether to operate on `GetDummyTarget()` for deferred breakpoints. `DoExecute()` validates input, calls the matching `Target::Create*Breakpoint` method, copies shared options with `CopyOverBreakpointOptions()`, prints the initial description, and warns when a real-target breakpoint has no resolved locations. If adding names or resolver preconditions fail, the code removes the just-created breakpoint by ID before returning an error.

`breakpoint set` centralizes older creation syntax by computing a `BreakpointSetType` from mutually exclusive option state. It then dispatches to target creation methods for file/line, address, function name, function regex, source regex, exception, or scripted breakpoints. It also handles default file lookup when only a line or source pattern is provided, disables prologue skipping when an explicit offset is supplied, and applies names/options after creation.

Mutation commands first acquire the target breakpoint-list mutex. `modify` verifies breakpoint or location IDs and copies set options either to a whole breakpoint or a specific `BreakpointLocation`. `enable` and `disable` operate on all allowed breakpoints when no IDs are supplied, or on verified breakpoints/locations otherwise. `delete` handles all-breakpoint deletion with confirmation unless forced, deletion of disabled breakpoints with optional exclusions, and the special case that location "deletion" disables locations rather than removing them.

Listing and clearing are read/selection operations. `list` chooses the real or dummy target, filters internal breakpoints based on options, and prints allowed breakpoints at brief/full/verbose detail. `clear` matches source file and line against existing breakpoints, deletes full matches, and reports the cleared descriptions.

Breakpoint names are managed as first-class target metadata. `name configure` validates names, optionally copies options from an existing breakpoint, configures live name permissions/options, and can set help text. `name add/delete` verifies breakpoint IDs and attaches or removes a name. `name list` prints configured name data and all breakpoints currently using each name.

Persistence commands serialize and restore breakpoint definitions. `write` verifies optional breakpoint IDs and calls `Target::SerializeBreakpointsToFile()`. `read` resolves the file, calls `Target::CreateBreakpointsFromFile()`, and prints newly created breakpoints; its option completion can parse the JSON file to suggest stored breakpoint names. Override commands add/list/delete scripted resolver overrides through target methods, supporting dummy-target storage for future targets.

## Dependencies

- Local command headers: `CommandObjectBreakpoint.h` and `CommandObjectBreakpointCommand.h`.
- Breakpoint model classes: `Breakpoint`, `BreakpointIDList`, `BreakpointLocation`, `BreakpointName`, `BreakpointOptions`, `BreakpointList`, and related smart-pointer types.
- Interpreter infrastructure: `CommandObjectParsed`, `CommandObjectRaw`, `CommandObjectMultiword`, `CommandInterpreter`, `CommandReturnObject`, `Options`, `OptionGroup`, `OptionGroupOptions`, generated `CommandOptions.inc`, and command completion helpers.
- Option and value helpers: `OptionArgParser`, `OptionGroupPythonClassWithDict`, `OptionValueBoolean`, `OptionValueFileColonLine`, `OptionValueString`, `OptionValueUInt64`.
- Target/runtime state: `Target`, `ExecutionContext`, `StackFrame`, `ThreadSpec`, `Language`, source manager defaults, and dummy-target support.
- Utility dependencies include `RegularExpression`, `StreamString`, `FileSpec`, `FileSpecList`, `StructuredData`, `FileSystem`, LLVM `Expected`, `Error`, and `formatv`.

## Integration Points

- The constructor exposes this file's functionality to the command interpreter under the `breakpoint` multiword command and wires in the separate `CommandObjectBreakpointCommand` subtree.
- Target methods are the primary backend integration: `CreateBreakpoint`, `CreateAddressInModuleBreakpoint`, `CreateExceptionBreakpoint`, `CreateFuncRegexBreakpoint`, `CreateSourceRegexBreakpoint`, `CreateScriptedBreakpoint`, name configuration APIs, serialization APIs, and resolver override APIs.
- `VerifyIDs()` is shared by this file and `CommandObjectBreakpointCommand.cpp`, making ID/name/range semantics consistent for breakpoint lifecycle commands and breakpoint action commands.
- Breakpoint names integrate command UX with target-side permissions. `AllowList`, `AllowDelete`, and `AllowDisable` influence bulk operations while explicit ID references still work.
- Dummy-target options let users configure breakpoints, names, and overrides before a concrete target exists; later target creation copies those settings into real targets.
- JSON read/write connects this command layer to breakpoint serialization format and file completion/name completion.

## Risks

- ID verification is permission-sensitive. Passing the wrong `BreakpointName::Permissions::PermissionKinds` can accidentally allow bulk operations on protected name groups or reject valid names.
- The code frequently assumes a target exists because command flags allow dummy targets. Commands that call `GetTarget()` rather than respecting dummy options must preserve those invariants.
- Several creation paths remove a breakpoint after an error. If `Create*Breakpoint` ever returns null with an error path that still dereferences `bp_sp`, rollback code must be audited.
- Source defaulting is context-dependent. `GetDefaultFile()` can fail without a selected frame or debug info, so commands accepting bare line numbers or patterns must report clear errors.
- Regex commands must distinguish regex syntax from user-expected globbing; the function-name paths add a warning for leading `*` or `?`, but source-pattern behavior is stricter.
- Breakpoint-list locking is critical around mutation/list/delete/name operations. New code should preserve lock coverage when iterating or mutating target breakpoint lists.
- Location delete semantics are surprising: `breakpoint delete 1.2` disables the location instead of removing it. Tests and documentation need to reflect that behavior.
- Many options are generated from `CommandOptions.inc`; adding or renaming options requires keeping table selection macros and parser switch cases synchronized.

## Test/Build Signals

- Build signals include successful compilation of this file with generated `CommandOptions.inc` sections for every `LLDB_OPTIONS_breakpoint_*` macro used here.
- Command tests should exercise creation by address, file/line, function name, function regex, source regex, exception, and scripted resolver, including dummy-target creation and unresolved-location warnings.
- Mutation tests should cover whole-breakpoint and location-specific `modify`, `enable`, `disable`, and `delete`, including last-created-breakpoint fallback when no ID is supplied.
- Name tests should cover attaching/removing names, name-configured options propagating to breakpoints, permission-gated bulk list/disable/delete operations, and explicit ID override behavior.
- Persistence tests should write selected/all breakpoints, append, read by stored name, and validate completion behavior against serialized JSON.
- Negative tests should cover invalid IDs, invalid locations, invalid breakpoint names, invalid regexes, missing default files, invalid language names, bad boolean/integer options, and confirmation cancellation for delete-all.
