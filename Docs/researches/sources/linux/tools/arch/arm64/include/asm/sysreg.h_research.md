# Research: sources/linux/tools/arch/arm64/include/asm/sysreg.h

## Purpose
- Provides arm64 system register encodings, feature-field definitions, and assembler/C macros for emitting system instructions from tool-side code.

## Important APIs/Data Structures
- `sys_reg()`, `sys_insn()`, and `sys_reg_Op0/Op1/CRn/CRm/Op2()` encode and decode the architectural system-register tuple.
- `__emit_inst()`, `SET_PSTATE_*()`, and `__SYS_BARRIER_INSN()` emit raw instructions even with assembler compatibility constraints.
- Large `SYS_*`, `ID_*`, `SCTLR_*`, `TCR_*`, `HCR_*`, `PAR_*`, and feature register field macros describe architected register encodings and bitfields.
- The header includes generated `asm/sysreg-defs.h` and supplements it with manual encodings still maintained in this file.
- `read_sysreg*`/`write_sysreg*` style consumers rely on these constants to name registers consistently.

## Control Flow
- There is no standalone executable flow; macros compose constants at preprocess/compile time.
- Instruction-emission macros select `.inst` or `.long` depending on assembler capability and endian configuration.
- Consumers generally encode a register with `sys_reg()`, optionally decode fields for matching, then emit or interpret access instructions.

## Dependencies
- Includes `linux/bits.h`, `linux/stringify.h`, `linux/kasan-tags.h`, and `asm/gpr-num.h`.
- Requires the generated include `asm/sysreg-defs.h`, produced by the arm64 tools Makefile from the architecture sysreg table.
- Assumes Linux-style config macros such as `CONFIG_BROKEN_GAS_INST`, `CONFIG_CPU_BIG_ENDIAN`, and feature typing macros are available when relevant.

## Integration Points
- Central include for arm64 tooling that decodes CPU features, emits low-level system instructions, or interprets trapped system-register accesses.
- Tightly coupled to `tools/arch/arm64/tools/Makefile`, which generates part of the register definition surface.
- Used together with `esr.h` and `cputype.h` for exception decoding and CPU capability identification.

## Risks
- Because this mirrors architecture ABI or kernel-side definitions for tools, local edits can silently desynchronize perf, KVM, or utility builds from the kernel contract.
- Generated and manual sections can diverge if the sysreg generator is not run after architecture table changes.
- Assembler fallback paths are sensitive to endianness and instruction encoding constants.
- Feature-field macros are numerous and similar; consumers can easily apply a field mask to the wrong register generation.

## Test/Build Signals
- Build signal is successful generation of `asm/sysreg-defs.h` followed by clean preprocessing/compilation of arm64 tools.
- Diffing generated output against kernel headers is an important sync signal.
- Consumer tests that decode known system-register encodings provide runtime confidence.
