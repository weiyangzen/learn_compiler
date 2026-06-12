# Research: sources/llvm-project/lldb/include/lldb/Target/UnixSignals.h

## Purpose

`UnixSignals.h` declares LLDB's configurable signal table for Unix-like targets, including signal names, descriptions, default and current stop/notify/suppress policies, signal codes, and hit-count statistics.

## Important APIs and Data Structures

- Factory APIs are `Create()` for an `ArchSpec` and `CreateForHost()`.
- Query/mutation APIs include `GetSignalInfo()`, `GetShouldSuppress()`, `SetShouldSuppress()`, `GetShouldStop()`, `SetShouldStop()`, `GetShouldNotify()`, `SetShouldNotify()`, and `ResetSignal()`.
- Iteration APIs include `GetFirstSignalNumber()`, `GetNextSignalNumber()`, `GetNumSignals()`, and `GetSignalAtIndex()`.
- `Signal` stores name, alias, description, code map, hit count, current bits, and default bits.
- `SignalCode` stores a description and print option (`None`, `Address`, `Bounds`, or `Sender`).

## Control Flow

Subclasses or process plug-ins populate the table with `AddSignal()` and `AddSignalCode()`. Runtime code queries whether an incoming signal should be suppressed, stop the target, and notify the user. Policy setters update current behavior and increment the version. Hit counts record signal stop frequency for diagnostics.

## Dependencies

The header depends on LLDB private types, `ArchSpec`, LLVM JSON, string refs/literals, optional values, maps, vectors, and signal/address/pid/uid scalar types.

## Integration Points

Process plug-ins expose `UnixSignals` to target stop handling. UI commands can display and edit signal policies. Statistics feed explanations for slow debug sessions caused by frequent signals.

## Risks

Signal tables are assumed stable after construction except for policy changes; adding/removing signals at runtime can invalidate expectations. Optional code/address/bounds/sender data must be formatted according to code print options. Version changes must track every policy mutation.

## Test/Build Signals

Signals include correct host/architecture signal table creation, name and alias lookup, policy reset to defaults, filtered signal lists, JSON hit-count statistics, and version increments after setters.
