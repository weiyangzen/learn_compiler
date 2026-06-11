# Research: sources/llvm-project/llvm/include/llvm/IR/LegacyPassNameParser.h

Source group: `group-006215-ed410e17fc55`
Grouped report: `Docs/researches/groups/group-006215-ed410e17fc55_research.md`

## `sources/llvm-project/llvm/include/llvm/IR/LegacyPassNameParser.h`
- Purpose: Command-line parser that auto-populates pass options from the legacy pass registry.
- Important symbols/configuration:
  - `PassNameParser` inherits both `PassRegistrationListener` and `cl::parser<const PassInfo *>`.
  - `initialize()` enumerates already-registered passes after base parser init.
  - `ignorablePass()` filters out passes with no CLI argument, no normal constructor, or subclass-defined exclusions.
  - `passRegistered()` adds literal options and hard-fails on duplicate pass arguments via `llvm_unreachable`.
  - `printOptionInfo()` sorts options by name before printing.
- Dependencies: pass registry (`PassInfo`, `PassRegistrationListener`), LLVM command-line library, raw streams, `array_pod_sort`.
- Integration role: Powers tools like `opt` that expose passes as `-passname` CLI flags in the legacy PM world.
- Risks:
  - Duplicate pass arguments are fatal.
  - Behavior depends on static registration order and global registry contents.
  - This is legacy-only plumbing and expected to phase out eventually.
- Study notes: Subclass hook `ignorablePassImpl` is the extension point for filtered parsers; compare with `FilteredPassNameParser` implementation elsewhere.
