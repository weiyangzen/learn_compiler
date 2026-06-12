# Research: sources/linux/arch/mips/include/asm/uasm.h

## Purpose
Provides the micro-assembler framework used by MIPS to build instruction streams programmatically at runtime or early boot. It defines label/relocation bookkeeping, opcode emission helpers, and exported symbol plumbing for generated handlers.

## Important APIs/Data Structures
Callable surface: `uasm_build_label`, `uasm_in_compat_space_p`, `uasm_rel_hi`, `uasm_rel_lo`, `UASM_i_LA_mostly`, `UASM_i_LA`, `uasm_r_mips_pc16`, `uasm_resolve_relocs`, `uasm_move_relocs`, `uasm_move_labels`. Key structs: `struct uasm_label`, `struct uasm_reloc`. Prominent macros/constants: `UASM_EXPORT_SYMBOL`, `Ip_u1u2u3`, `Ip_u2u1u3`, `Ip_u3u2u1`, `Ip_u3u1u2`, `Ip_u1u2s3`, `Ip_u2s3u1`, `Ip_s3s1s2`, `Ip_u2u1s3`, `Ip_u2u1msbu3`, `Ip_u1u2`, `Ip_u2u1`.

## Control Flow
Control flow is builder-driven: callers append instructions, register relocations/labels, then resolve or move them as handlers are copied into final memory. Many inline helpers encode common branch and load-address forms in ABI-aware ways.

## Dependencies
Direct dependencies: `linux/types.h`, `linux/export.h`. These includes show whether the header is binding to generic kernel helpers, other MIPS arch contracts, or exported uapi definitions.

## Integration Points
Critical dependency for TLB exception handler generation and any other MIPS code that synthesizes instruction sequences instead of shipping static assembly blobs.

## Risks
High because generated code is hard to debug. Relocation mistakes or wrong instruction encodings often produce crashes only on the specific exception path that uses the synthesized handler.

## Test/Build Signals
Build behavior depends on `CONFIG_EXPORT_UASM`, `CONFIG_64BIT`, `CONFIG_CPU_NOP_WORKAROUNDS`. The header is comparatively large at about 328 lines, which usually means broad config and ABI coverage rather than a single narrow helper. Extern or inline entry points exposed here include `uasm_build_label`, `uasm_in_compat_space_p`, `uasm_rel_hi`, `uasm_rel_lo`, `UASM_i_LA_mostly`, `UASM_i_LA`, `uasm_r_mips_pc16`, `uasm_resolve_relocs`.
