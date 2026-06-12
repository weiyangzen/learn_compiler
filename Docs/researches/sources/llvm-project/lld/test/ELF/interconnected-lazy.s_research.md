# Research: sources/llvm-project/lld/test/ELF/interconnected-lazy.s
## Purpose
This file checks archive/lazy symbol resolution when object members have interconnected dependencies. Source comments emphasize: # foo and __foo are interconnected and defined in two lazy object files. # Test we resolve both to the same file.

## Important APIs/Data Structures
- The observable structures are archive members, lazy symbols, undefined references, resolved definitions, and the final symbol/relocation graph.
- Target coverage in this file is x86-64.
- Specific exercised features: multi-input lit fixture generation.
- Notable symbols/labels: `_start`, `a`, `foo`, `__foo`, `b`.

## Control Flow
- The lit flow splits embedded fixtures, then assembles one or more objects with `llvm-mc`, then links them with `ld.lld` under the tested options.
- Representative commands: `split-file %s %t`; `llvm-mc -filetype=obj -triple=x86_64 %t/main.s -o %t/main.o`; `llvm-mc -filetype=obj -triple=x86_64 %t/a.s -o %t/a.o`; `llvm-mc -filetype=obj -triple=x86_64 %t/b.s -o %t/b.o`; `... (1 more RUN lines)`.
- Validation uses `FileCheck`.

## Dependencies
- requires `x86`
- target triples `x86_64`
- tools `llvm-mc`, `ld.lld`, `split-file`, `FileCheck`

## Integration Points
- Integrates archive reader lazy loading with symbol-table resolution, object extraction, and final link diagnostics/output checks.
- The assertions bind command-line behavior to concrete ELF output so target backend changes, symbol table changes, and synthetic-section layout changes are caught together.

## Risks
- Archive extraction order bugs can leave valid cyclic or mutual dependencies unresolved, or extract too much and perturb symbol resolution.
- The checks are sensitive to layout, symbol ordering, and target-specific encodings; unrelated implementation changes can require careful review of whether FileCheck updates represent intended behavior.

## Test/Build Signals
- Contains 5 RUN line(s), 7 CHECK-related line(s), and 42 total source lines.
- Primary validation tools: `FileCheck`.
- A successful link plus matching inspection output is the main build signal.
- It is gated by lit requirements: `x86`.
