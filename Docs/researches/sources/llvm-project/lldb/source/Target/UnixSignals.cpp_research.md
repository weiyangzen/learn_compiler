# Research: sources/llvm-project/lldb/source/Target/UnixSignals.cpp

## Purpose
`UnixSignals.cpp` implements LLDB's Unix signal table, default signal policies, OS-specific signal factory selection, signal-code descriptions, filtering, mutation, hit counts, and structured statistics.

## Important APIs and data structures
- `UnixSignals::Signal` stores name, alias, description, current suppress/stop/notify policy, defaults, codes, and hit count.
- `UnixSignals::Create()` selects Linux, FreeBSD, NetBSD, OpenBSD, or generic Unix signals from an `ArchSpec`.
- `Reset()` builds the generic Darwin-ordered signal table.
- `AddSignal()`, `AddSignalCode()`, and `RemoveSignal()` mutate `m_signals` and versioning.
- Getters/setters expose suppress, stop, and notify policy by number or name.

## Control flow
The default constructor calls `Reset()` to populate standard signals. `CreateForHost()` caches a host-specific signal table. Signal lookup by name checks full name, alias, short name without `SIG`, short alias, and finally numeric parsing. `GetSignalDescription()` combines signal name, optional signal-code descriptions, and optional fault address, bounds, or sender metadata depending on each code's print option. Filtering walks the ordered map of signal numbers and applies optional policy predicates. Hit-count statistics emit JSON entries only for signals that have been seen.

## Dependencies
The file depends on OS-specific signal subclasses from `Plugins/Process/Utility`, `HostInfo`, `ArchSpec`, LLVM triples/string utilities, optional values, streams, and JSON support.

## Integration points
Processes and targets use `UnixSignals` to decide whether incoming signals should be suppressed, stop execution, and notify the user. OS-specific subclasses customize the base table. Statistics consumers use `IncrementSignalHitCount()` and `GetHitCountStatistics()`.

## Risks
The generic signal table is documented as Darwin-specific and should not be modified for other OSes; platform subclasses must adjust it. `GetShortName()` blindly strips the first three characters, so it assumes signal names and aliases use the `SIG` prefix when short-name matching is intended. `ResetSignal()` restores defaults but does not increment `m_version`, unlike other policy mutations.

## Test/build signals
Tests should cover OS factory selection, default generic policies, name and numeric lookup, aliases and short names, signal-code formatting for address/bounds/sender options, filtering combinations, version increments, reset behavior, and hit-count JSON. Build coverage requires process utility signal subclasses and host architecture support.
