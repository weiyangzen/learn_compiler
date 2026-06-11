# Research: sources/llvm-project/clang/lib/Driver/ToolChains/Haiku.h

Source group: `group-004905-ae111566f0a8`
Grouped report: `Docs/researches/groups/group-004905-ae111566f0a8_research.md`

## `sources/llvm-project/clang/lib/Driver/ToolChains/Haiku.h`
- Purpose: declares the Haiku linker tool and `Haiku` toolchain specialization.
- Important symbols:
  - `tools::haiku::Linker`
  - `toolchains::Haiku`, overriding linker choice, include paths, sanitizer support, debug defaults, PIC defaults, and native LLVM support.
  - Default linker is `ld.lld`.
- Dependencies: `Gnu.h`, `Driver.h`, `ToolChain.h`.
- Integration role: exposes Haiku as a `Generic_ELF` derivative with Haiku-specific defaults.
- Risks: policy is split between defaults here and runtime behavior in `.cpp`; the default linker being `ld.lld` matters for downstream compatibility assumptions.
- Study notes: the header shows Haiku is intentionally close to generic ELF/GNU behavior, with only a small override set.
