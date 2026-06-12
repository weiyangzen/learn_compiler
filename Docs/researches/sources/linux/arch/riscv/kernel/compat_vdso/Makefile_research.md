# Research: sources/linux/arch/riscv/kernel/compat_vdso/Makefile

## Purpose
Defines how the 32-bit compat VDSO shared object is assembled, linked, stripped, and turned into generated symbol-offset headers for the RISC-V kernel build.

## Important APIs/Data Structures
- `compat_vdso-syms` lists exported entry points: `rt_sigreturn`, `getcpu`, and `flush_icache`.
- `COMPAT_CC_FLAGS` and `COMPAT_LD_FLAGS` select RV32 code generation and linker emulation.
- Targets include `compat_vdso.so`, `compat_vdso.so.dbg`, `compat_vdso.lds`, and generated `include/generated/compat_vdso-offsets.h`.

## Control Flow
The Makefile assembles each `.S` wrapper with a compat RV32 toolchain configuration, links the debug shared object with the compat linker script first in the argument list, strips/export-filters it into the shipped `.so`, then runs `nm | gen_compat_vdso_offsets.sh | sort` to emit offset macros. `compat_vdso.o` is forced to depend on the built shared object.

## Dependencies
Depends on standard kernel build rules, objcopy/nm/ld, the helper shell script, and the wrapper assembly files in the same directory.

## Integration Points
Produces the compat VDSO blob used by the kernel and the generated offsets header used by architecture code that needs symbol offsets inside that blob.

## Risks
- Toolchain ISA flag handling is fragile enough to warrant explicit `zifencei/zicsr` logic.
- Export filtering must stay aligned with `compat_vdso-syms`; otherwise symbols may disappear from the final image or offsets header.

## Test/Build Signals
- `obj-y += compat_vdso.o` ties the artifact into the architecture build.
- `CPPFLAGS_compat_vdso.lds += -DCOMPAT_VDSO` is the build signal that the shared linker script is being specialized for the compat image.
