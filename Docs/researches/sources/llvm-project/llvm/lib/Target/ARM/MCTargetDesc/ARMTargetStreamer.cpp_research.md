# Research: sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMTargetStreamer.cpp

Source group: `group-006489-2afecae6cba2`
Grouped report: `Docs/researches/groups/group-006489-2afecae6cba2_research.md`

## `sources/llvm-project/llvm/lib/Target/ARM/MCTargetDesc/ARMTargetStreamer.cpp`
- Purpose: base ARM target streamer implementation shared across object/asm/null streamers, including constant-pool support, raw instruction-byte emission, and target attribute emission.
- Key state: `ARMTargetStreamer` owns `AssemblerConstantPools` and provides `addConstantPoolEntry`, `emitCurrentConstantPool`, and `emitConstantPools`.
- Important logic: `emitInst` serializes ARM or Thumb encodings into bytes while handling endian differences and Thumb 32-bit halfword ordering. `emitTargetAttributes` derives `.eabi_attribute` style metadata from `MCSubtargetInfo`.
- Dependencies: MC streamer/context/asm info, constant-pool support, ARM build attribute enums, target features from `ARMSubtargetInfo`.
- Integration role: abstraction point for per-format streamers. Generic behavior lives here; ELF/Mach-O/COFF subclasses override format-specific directives and metadata emission.
- Notable configuration mapping: `getArchForCPU`, `isV8M`, and the long `emitTargetAttributes` ladder translate feature bits into architecture profile, ISA usage, FPU/MVE/DSP/divide/unaligned/TZ/virtualization/PACBTI attributes.
- Risks: feature-to-attribute mapping is policy-heavy and easy to regress when new ARM extensions appear. `emitInst` is sensitive to suffix interpretation (`'\0'`, `'n'`, `'w'`) and byte ordering.
- Study notes: if investigating `.arch`, `.fpu`, `.eabi_attribute`, or constant-pool emission behavior, this is the file. The many no-op virtual methods define the target-streamer surface expected by object-format subclasses.
