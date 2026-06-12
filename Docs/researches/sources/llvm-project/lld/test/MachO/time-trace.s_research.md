# Research: sources/llvm-project/lld/test/MachO/time-trace.s

## Purpose
This Mach-O lit test covers linker time-trace JSON emission. It drives LLVM/lld tools with lit RUN lines and checks diagnostics, object layout, symbol tables, YAML, or disassembly output.

## Important APIs/Data Structures
- Commands/substitutions: %lld, llvm-mc, FileCheck, cat, python.
- Symbols/directives/data keys: .globl _main, _main.
- FileCheck/check prefixes: CHECK, CHECK-NEXT.
- Feature annotations: XFAIL: main-run-twice; REQUIRES: x86.

## Control Flow
lit expands `%s`, `%t`, `%p`, and target substitutions, then runs: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld --time-trace --time-trace-granularity=0 -o %t1.macho %t.o; cat %t1.macho.time-trace   | %python -c 'import json, sys; json.dump(json.loads(sys.stdin.read()), sys.stdout, sort_keys=True, indent=2)'   | FileCheck %s; %lld --time-trace=%t2.json --time-trace-granularity=0 -o %t2.macho %t.o; ... (6 RUN directives total)

## Dependencies
- Tooling: %lld, llvm-mc, FileCheck, cat, python.
- Lit constraints: XFAIL: main-run-twice; REQUIRES: x86.
- Mach-O object/link semantics and Apple target triples are part of the expected behavior.

## Integration Points
The file is a direct lld regression test. It integrates with LLVM tools, FileCheck prefixes, object/YAML conversion, and target-specific linker behavior.

## Risks
- RUN command order, temporary paths, and negative checks can accidentally weaken or invert the regression.
- FileCheck patterns are intentionally exact enough to catch regressions but can require updates after diagnostic or formatting changes.

## Test/Build Signals
- Run with lit; this file has 6 RUN directive(s).
- FileCheck evidence: 12 representative local check line(s), prefixes CHECK, CHECK-NEXT.
- Successful assembly/link/object dump/YAML conversion through the listed tools is the build signal.

## Local Evidence
- File length: 47 lines.
- Command summary: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %s -o %t.o; %lld --time-trace --time-trace-granularity=0 -o %t1.macho %t.o; cat %t1.macho.time-trace   | %python -c 'import json, sys; json.dump(json.loads(sys.stdin.read()), sys.stdout, sort_keys=True, indent=2)'   | FileCheck %s; %lld --time-trace=%t2.json --time-trace-granularity=0 -o %t2.macho %t.o; ... (6 RUN directives total)
- Representative symbols/data:
  - `.globl _main`
  - `_main`
- Representative checks:
  - `CHECK: "beginningOfTime": {{[0-9]{16},}}`
  - `CHECK-NEXT: "traceEvents": [`
  - `CHECK: "dur":`
  - `CHECK-NEXT: "name":`
  - `CHECK-NEXT: "ph":`
  - `CHECK-NEXT: "pid":`
