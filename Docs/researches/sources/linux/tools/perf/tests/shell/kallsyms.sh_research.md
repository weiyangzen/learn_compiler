# Research: sources/linux/tools/perf/tests/shell/kallsyms.sh

## Purpose
Tests `perf kallsyms` lookup for a known kernel symbol and a known absent symbol.

## Important APIs/Data Structures
Uses `/proc/kallsyms`, target symbol `schedule`, absent symbol `ErlingHaaland`, and `perf kallsyms`.

## Control Flow
The script skips if `/proc/kallsyms` is unreadable. It runs `perf kallsyms schedule`, tolerates permission-related skip if direct grep can see the symbol but perf fails, fails if output says not found, and confirms a bogus symbol reports not found.

## Dependencies
Requires readable kallsyms and permissions compatible with kernel pointer restrictions.

## Integration Points
Validates perf's kernel symbol lookup utility against procfs symbol data.

## Risks
Kernel configs or symbol restrictions can force skips. The chosen bogus name is assumed absent.

## Test/Build Signals
Exit 2 for unreadable/unusable kallsyms, 1 for wrong lookup behavior, 0 for pass.
