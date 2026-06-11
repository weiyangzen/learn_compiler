# Research: sources/llvm-project/clang/lib/Basic/Targets/ARM.h

Source group: `group-004853-d5e3e73f9668`
Grouped report: `Docs/researches/groups/group-004853-d5e3e73f9668_research.md`

## `sources/llvm-project/clang/lib/Basic/Targets/ARM.h`
- Purpose: Declares the ARM target-info family and the cached state needed to model ARM/Thumb front-end semantics.
- Important symbols/config: bitfield-backed enums for `FPUMode`, `MVEMode`, `HWDivMode`; stores ABI/CPU strings, cached parser outputs (`ArchISA`, `ArchKind`, `ArchProfile`, `ArchVersion`, `CPUAttr`, `CPUProfile`), and many feature bits; declares helpers for architecture setup, atomic sizing, Thumb capability, MVE/CDE detection, and macro subsets.
- Dependencies/integration: subclasses cover little/big endian plus Windows, MinGW, Cygwin, Apple Mach-O, and Darwin variants; interfaces with `TargetInfo` for branch protection, feature maps, builtins, asm, EH registers, and ABI properties.
- Risks: many critical properties are compacted into bitfields, making it easy to miss initialization/reset requirements when adding features; header comments show some behavior is compatibility-driven rather than architecture-pure.
- Study notes: use this as the glossary for fields referenced in `ARM.cpp`; especially track `FPU`, `HW_FP`, `LDREX`, and `CPUAttr`, since many macros derive from them.
