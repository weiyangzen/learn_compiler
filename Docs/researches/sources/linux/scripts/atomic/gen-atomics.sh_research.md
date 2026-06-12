# Research: sources/linux/scripts/atomic/gen-atomics.sh

## Purpose

`gen-atomics.sh` is the top-level atomic header regeneration driver. It invokes the individual atomic generator scripts and writes their outputs into the kernel include tree.

## Important APIs and Data Structures

- Variables: `ATOMICDIR`, `ATOMICTBL`, and `LINUXDIR` locate generator scripts, `atomics.tbl`, and the kernel source root.
- The embedded script/header table maps generator scripts to output paths: instrumented atomic, atomic long, architecture fallback, and Rust atomic helpers.
- Each generated file receives a trailing `// <sha1>` line computed from the generated content.

## Control Flow

The script prints a table of generator/output pairs into a `while read script header args` loop. For each row, it executes the generator with `/bin/sh`, passing `atomics.tbl` and any extra args, redirects output to the target include path, computes `sha1sum` of that file, and appends the hash as a comment.

## Dependencies

It depends on `/bin/sh`, `sha1sum`, the sibling generator scripts, `atomics.tbl`, and the Linux include directory layout. It assumes it is run from the checked-out kernel tree where `scripts/atomic/../..` resolves to the source root.

## Integration Points

This is the manual or build-maintenance entry point for refreshing generated atomic headers. The generated files are consumed by core kernel C code and by Rust helper code under `rust/helpers/atomic.c`.

## Risks

The script overwrites generated include files directly. If a generator fails after truncating a target, the tree can be left with an invalid generated file. The appended hash is sensitive to any generator output change and can reveal accidental churn, but it also means manual edits are not durable.

## Test and Build Signals

Signals include successful completion of all four generator invocations, changed hashes only when generator inputs changed intentionally, and clean builds of C and Rust atomic helper consumers after regeneration.
