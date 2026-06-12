# Research: sources/gcc/libgo/go/debug/elf/testdata/multiple-code-sections.c

## Purpose
This fixture forces an ELF executable to contain code in more than one section so parser tests can validate relocation and range handling across separated text areas. The comment explicitly targets relocation-heavy debug and range scenarios.

## Important APIs/Data Structures
`func` is annotated with `__attribute__((section(".separate_section")))`, making it the critical interface. `main` returns `0`, while the build notes reference stripped outputs and variants with and without relocation entries.

## Control Flow
Runtime flow is trivial: `func` returns `0`, and `main` returns `0`. The meaningful effect is external, where the linker places `func` into `.separate_section`, yielding an ELF image with multiple executable code regions.

## Dependencies
The file depends on GCC, GNU ld options such as `--emit-relocs`, `--discard-none`, and `-zmax-page-size=1`, plus optional `strip` processing. It does not depend on libraries beyond standard program startup.

## Integration Points
`debug/elf` tests use the resulting binary or stripped debug companion to verify section discovery, relocation parsing, and address-range interpretation when code is not confined to a single `.text` section. It likely complements DWARF range tests at the container-format level.

## Risks
This fixture is highly toolchain-sensitive because section naming, relocation presence, and stripping behavior vary across linkers and versions. The documented commands should be treated as part of the fixture contract; drifting from them can invalidate parser expectations.

## Test/Build Signals
The long build and strip comment is the main signal and is unusually specific, which suggests prior regressions drove this fixture. The custom section attribute directly encodes the scenario under test: multiple code-bearing sections in one ELF image.
