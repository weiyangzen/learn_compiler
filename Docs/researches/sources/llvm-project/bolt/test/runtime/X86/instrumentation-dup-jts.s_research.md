# Research: sources/llvm-project/bolt/test/runtime/X86/instrumentation-dup-jts.s

## Purpose
This regression test verifies that BOLT instrumentation safely duplicates a shared jump table used by multiple indirect jumps.

## Important APIs and Data Structures
Important symbols are `interp`, `main`, and jump table `jt.2397`. The assembly uses `movq jt.2397(,%rax,8), %rax` followed by `jmp *%rax`, the pattern that previously confused the matcher.

## Control Flow
The test builds and instruments the interpreter, runs it with bytecode `120`, then optimizes with collected fdata and checks finalized successor profiles for the two independent indirect jumps.

## Dependencies
It depends on x86_64 assembly, BOLT runtime instrumentation, jump-table detection/duplication, and FileCheck.

## Integration Points
It integrates instrumentation edge splitting with jump-table cloning and profile attribution.

## Risks
If both indirect jumps share one patched table, split edges and profiles can be mixed, producing wrong control flow or counts.

## Test/Build Signals
Signals are successful instrumented and optimized runs plus finalized output showing distinct successor counts for the two jump sites.
