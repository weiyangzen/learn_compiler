# Research: sources/linux/arch/arm64/lib/copy_template.S

## Purpose
This file is the shared bulk-copy algorithm template used by both user-copy directions. It implements size-tiered copying with alignment handling, short-copy tails, and a cache-line-aligned large-copy loop.

## Important APIs/Data Structures
It is not an exported symbol itself; instead it assumes macros like `ldrb1`, `strb1`, `ldp1`, `stp1`, and optionally `cpy1` are defined by the including file. It uses register aliases such as `dstin`, `src`, `count`, `dst`, and vector-like register pairs `A_l` through `D_h`.

## Control Flow
The template divides copies by size, handles initial misalignment, copies small tails directly, and for large ranges enters a 64-byte pipelined loop aligned to a cache line. Including wrappers determine whether each load/store is ordinary kernel memory access or fault-aware user access.

## Dependencies
Its dependencies are contractual rather than textual: it must be included from files that provide the expected load/store/copy macros and register aliases. In this subset those callers are [`sources/linux/arch/arm64/lib/copy_from_user.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/copy_from_user.S) and [`sources/linux/arch/arm64/lib/copy_to_user.S`](/home/sansha-2/Github/learn_compiler/sources/linux/arch/arm64/lib/copy_to_user.S).

## Integration Points
This template keeps the two uaccess copy directions behaviorally aligned while letting each wrapper inject different fault semantics for loads and stores. It is also the place where future throughput changes would automatically affect both wrappers.

## Risks
Template coupling is the main risk: a register-name or macro contract change in one wrapper can silently break the shared algorithm. Because this file is included textually, local edits can have asymmetric effects if the two wrappers define slightly different access primitives.

## Test/Build Signals
There is no standalone build target; the signal is successful assembly of both including files. Runtime signals come from `copy_from_user` and `copy_to_user` correctness and fault-path tests across small, medium, and large sizes.
