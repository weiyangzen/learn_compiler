# Research: sources/llvm-project/lld/test/ELF/arm-bl-v4t.s

## Purpose

`sources/llvm-project/lld/test/ELF/arm-bl-v4t.s` is an LLVM lld ELF lit test for ARM BL/BLX interworking for ARMv4T. It drives ARM ELF assembly or object fixtures through the linker and records the expected successful link-time lowering and output verification with FileCheck-style assertions.

Inline test notes emphasize: On Armv4T there is no blx instruction so long branch/exchange looks slightly.

## Important APIs and Data Structures

- Lit feature gates: `arm`.
- Command surface: `split-file`, `llvm-mc`, `ld.lld`, `llvm-objdump`, `FileCheck`.
- Symbol fixtures include `_start`, `thumb_start`, `target`, `thumb_target` plus local labels used by the assembly body.
- Section fixtures exercise `.low`, `.high`.
- `split-file` subfiles: `a.s`, `far.lds`, `near.lds`.
- FileCheck prefixes used for expected output include `FAR`, `NEAR`, `FAR-PIE`, `FAR-EB`, `FAR-EB-PIE`, `FAR-LABEL`, `FAR-NEXT`, `FAR-EMPTY`, `FAR-EB-LABEL`, `FAR-EB-NEXT`.
- Topic-specific data includes `thunk`, `ABI` markers, relocation modifiers, note bits, or output labels.

## Control Flow

The test first expands embedded `#---` fixtures with `split-file`, creating separate object, linker-script, version-script, or shared-library inputs. It assembles the relevant fixture inputs with `llvm-mc` for the target triple and CPU/ABI options named by the RUN lines. `ld.lld` then links executables, shared objects, relocatable outputs, or expected-failure invocations with the options under test. Inspection tools decode relocations, notes, symbol tables, sections, dynamic tags, hex dumps, or disassembly, and FileCheck binds those observations to stable expectations.

## Dependencies

- lit target feature `arm`
- `split-file`
- `llvm-mc`
- `ld.lld`
- `llvm-objdump`
- `FileCheck`
- lld ELF driver

## Integration Points

- ARM target backend branch relocation, interworking, attributes, mapping-symbol, and thunk-generation paths.
- LLVM lit regression infrastructure through FileCheck prefixes that encode externally visible behavior.
- Disassembly checks connect linker decisions to concrete instruction encodings and target addresses.

## Risks

- Thunk placement is affected by section ordering, alignment, branch ranges, PLT use, and multi-pass convergence.

## Test and Build Signals

- Runs only when lit reports `arm` support.
- Contains 19 RUN line(s); success requires every assembly/link/inspection pipeline to match its FileCheck expectations.
- Disassembly output is a build signal for exact instruction selection, thunk layout, and resolved branch targets.
