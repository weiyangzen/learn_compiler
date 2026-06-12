# Research: sources/llvm-project/lldb/source/Target/TargetProperties.td

## Purpose

This TableGen file declares LLDB settings under the `target`, `target.experimental`, `target.process`, `target.process.experimental`, `target.process.thread`, `platform`, and `language` paths. The generated property tables are consumed by implementation files such as `Thread.cpp`, which includes `TargetProperties.inc` and `TargetPropertiesEnum.inc` for strongly indexed property access.

## Important APIs/Data Structures

The file uses `Property<name, type>` records with attributes such as `Global`, `DefaultTrue`, `DefaultFalse`, `DefaultStringValue`, `DefaultUnsignedValue`, `DefaultEnumValue`, `ElementType`, and `EnumValues`. The thread-facing properties include `step-in-avoid-nodebug`, `step-out-avoid-nodebug`, `step-avoid-regexp`, `step-avoid-libraries`, `trace-thread`, `max-backtrace-depth`, and `single-thread-plan-timeout`.

## Control Flow

There is no runtime control flow. TableGen groups records by `let Definition` and `Path`; LLDB's build generates C++ property metadata and enum indexes from these declarations.

## Dependencies

It includes `../../include/lldb/Core/PropertiesBase.td`. Enum-valued properties depend on option-value symbols named in `OptionEnumValues(...)`, such as dynamic value, C++ std module, Objective-C runtime metadata, inline breakpoint, disassembly, load-script, follow-fork, and load-level options.

## Integration Points

`ThreadProperties` in `Thread.cpp` reads thread settings by enum index. `ThreadList::WillResume` uses the process `always-run-thread-names` setting. Expression-call plans are affected by process settings for ignoring breakpoints and unwinding on expression errors via the options objects that carry those policies.

## Risks

Generated enum indexes must stay aligned with generated property arrays. Default changes have broad user-visible debugger behavior impact, especially stepping policy, expression behavior, breakpoint relocation, symbol loading, and process launch settings. Global settings can also alter all targets or threads unexpectedly.

## Test/Build Signals

The key build signal is successful TableGen generation of `TargetProperties.inc` and `TargetPropertiesEnum.inc` and successful compilation of users such as `Thread.cpp`. Behavioral test signals should cover settings lookup, defaults, overrides, and stepping/expression behavior for the thread and process properties.
