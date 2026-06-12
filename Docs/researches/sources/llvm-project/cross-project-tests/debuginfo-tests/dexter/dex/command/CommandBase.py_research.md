# Research: sources/llvm-project/cross-project-tests/debuginfo-tests/dexter/dex/command/CommandBase.py

## Purpose
This file defines the base contract for all Dexter source-embedded commands. It gives command classes a common metadata shape and default hooks used by parsers, controllers, and scoring logic.

## Important APIs/Data Structures
`StepExpectInfo` is a namedtuple containing `expression`, `path`, `frame_idx`, and `line_range`; debugger implementations use it to decide when a watch is active. `CommandBase` stores parser-filled metadata (`raw_text`, `path`, `lineno`) and defines `get_name`, `get_subcommands`, `get_watches`, and `eval` as the command interface.

## Control Flow
Concrete command constructors call `super().__init__()`. The parser later assigns source metadata after evaluating a command expression. Controllers gather watches by calling `get_watches()` and command evaluators later call `eval(...)` with the relevant runtime data.

## Dependencies
The file depends on `collections.namedtuple` and `abc`. Downstream dependencies are broad: command implementations inherit from `CommandBase`, and debugger code imports `StepExpectInfo`.

## Integration Points
`ParseCommand._build_command` instantiates concrete commands and sets metadata. `DebuggerBase.watch_is_active`, debugger adapters, and controllers consume `StepExpectInfo` objects emitted by command `get_watches()` implementations.

## Risks
The base class is permissive: default `get_watches()` returns an empty set and default `eval()` is abstract in intent but not enforced for all subclasses. Metadata is assigned after construction, so constructors cannot rely on `path` or `lineno`.

## Test/Build Signals
Signals are parser and command unit tests that instantiate commands and verify metadata-sensitive behavior. Import failures here break nearly every Dexter command module.
