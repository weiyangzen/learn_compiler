# Research: sources/linux/arch/loongarch/include/uapi/asm/sigcontext.h

## Purpose
Defines the LoongArch signal context record that userspace handlers, debuggers, and C libraries must understand.

## Important APIs/Data Structures
Key types: `sigcontext`, `sctx_info`, `fpu_context`, `lsx_context`, `lasx_context`, `lbt_context`. Notable macros/constants: `_UAPI_ASM_SIGCONTEXT_H`, `SC_USED_FP`, `SC_ADDRERR_RD`, `SC_ADDRERR_WR`, `CONTEXT_INFO_ALIGN`, `FPU_CTX_MAGIC`, `FPU_CTX_ALIGN`, `LSX_CTX_MAGIC`, `LSX_CTX_ALIGN`, `LASX_CTX_MAGIC`.

## Control Flow
There is no kernel-internal runtime flow here; the file defines stable ABI layout and constant choices that userspace and the kernel must interpret identically.

## Dependencies
Direct dependencies visible in this file include `linux/types.h`.

## Integration Points
The primary integration boundary is userspace: libc, debuggers, VMM tooling, perf/BPF tools, and other ABI consumers must match the constants and layouts exactly.

## Risks
Because this is UAPI, field reordering or constant drift can break userspace even if the kernel itself still builds.

## Test/Build Signals
The strongest signal is successful header export/userspace build compatibility, especially whether generated syscall/UAPI headers install cleanly and are consumed by libc/tooling without ABI mismatches. ABI and fault-path testing matter more than unit tests because correctness depends on exact register layouts and exception recovery behavior.
