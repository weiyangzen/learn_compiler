# Research: sources/linux/arch/loongarch/kernel/module.c

## Purpose
Implements LoongArch module relocation handling and post-load finalization, including support for the LoongArch stack-operator relocation family, PLT/GOT generation, alternatives, ORC unwinding, and module ftrace trampolines.

## Important APIs/data structures
- `apply_relocate_add()` is the central RELA relocation walker.
- `reloc_rela_handlers[]` maps LoongArch relocation types to handler functions.
- `rela_stack` emulates the LoongArch relocation stack machine for `R_LARCH_SOP_*` relocations.
- `module_finalize()` applies alternatives, initializes unwind metadata, and seeds ftrace PLTs.

## Control flow
- The relocation path walks every RELA entry, resolves the referenced symbol value plus addend, chooses a handler, and applies the patch at the destination location.
- Stack-operator relocations push, duplicate, combine, and later pop values into instruction immediate fields, with explicit overflow and alignment checks.
- Branch and GOT/PC-relative relocations synthesize PLT or GOT entries when a direct range cannot encode the target.
- For special `PCADD_LO12` cases, the code searches neighboring relocation entries for the matching HI20 record to compute a consistent low-part fixup.
- Finalization scans section names and then applies runtime alternatives, registers ORC unwind data, and emits ftrace trampoline PLT entries when dynamic ftrace is enabled.

## Dependencies
- ELF/module loader APIs, LoongArch instruction encoding helpers, alternatives support, and unwind infrastructure.
- `module-sections.c` for section sizing and GOT/PLT emission helpers.
- Dynamic ftrace definitions such as `FTRACE_ADDR` and optional module trampoline storage in `mod->arch`.

## Integration points
- Called by the generic module loader for LoongArch-specific relocation and finalization.
- Unwind metadata registration lets module code participate in stack tracing and ORC unwinding.
- Alternative patching and ftrace trampoline setup tie module text into runtime patching and tracing subsystems.

## Risks
- The relocation set is large and partially stack-machine based; unsupported or subtly malformed relocations fail the module load.
- Overflow and alignment checks are strict by design; relaxing them would risk corrupted executable code.
- The HI20/LO12 pairing search assumes relocation metadata consistency inside the section.

## Test/build signals
- Successful insertion of modules using far calls, GOT references, alternatives, ORC unwind tables, and ftrace is the main runtime proof.
- Error paths are verbose and specific, which helps loader diagnostics.
- Build-time coupling is high to instruction layout headers and relocation enums.
