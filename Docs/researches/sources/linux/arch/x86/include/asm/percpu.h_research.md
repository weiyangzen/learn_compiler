# Research: sources/linux/arch/x86/include/asm/percpu.h

## Purpose
Implements the x86 architecture-specific per-CPU access model, including segment-relative addressing, inline asm accessors, and helpers for raw per-CPU pointer derivation.

## Important APIs/Data Structures
- `__percpu_seg`, `PER_CPU_VAR(...)`, and the named-address-space support macros decide whether per-CPU references use `%gs` on x86-64 or `%fs` on x86-32 and whether the compiler can model that natively.
- `arch_raw_cpu_ptr()` and `__my_cpu_offset` provide the fast path for turning a per-CPU symbol into the current CPU's concrete pointer.
- The `__raw_cpu_read/write`, `percpu_unary_op`, `percpu_binary_op`, `percpu_add_op`, and related macro families build single-instruction per-CPU accesses for 1/2/4/8-byte values.
- Size-specific helpers like `__pcpu_type_*`, `__pcpu_op_*`, and `__pcpu_reg_imm_*` centralize the operand encoding decisions behind those accessors.

## Control Flow
The control flow is mostly in macros. Build-time feature tests choose between compiler-supported segment address spaces and explicit inline asm. The accessors then expand into size-specific `mov`, `add`, `inc`, `dec`, `xadd`, or exchange sequences, often optimizing constant +/-1 arithmetic into unary instructions.

## Dependencies
- Includes: `<linux/args.h>`, `<linux/bits.h>`, `<linux/build_bug.h>`, `<linux/stringify.h>`, `<asm/asm.h>`, `<asm-generic/percpu.h>`.
- Configuration gates visible in this header: `CONFIG_X86_64`, `CONFIG_SMP`, `CONFIG_CC_HAS_NAMED_AS`, `CONFIG_USE_X86_SEG_SUPPORT`, `CONFIG_X86_32`, `CONFIG_UML`.
- Externally supplied state or entry points referenced directly: `extern __typeof__(_type) *_name##_early_ptr; \`, `extern __typeof__(_type) _name##_early_map[]`, `extern __typeof__(_type) *_name##_early_ptr; \`, `extern __typeof__(_type) _name##_early_map[]`.
- Callable surface visible from this header includes `DECLARE_PER_CPU_CACHE_HOT`.

## Integration Points
- Underpins x86 implementations of preemption counters, posted interrupt descriptors, scheduler state, and many other hot per-CPU fields.
- Depends on `asm/asm.h` plus generic type-checking helpers so high-level code can express per-CPU operations without arch-specific assembly at each call site.

## Risks
- This is one of the hottest paths in the architecture; incorrect constraints or type casts can silently corrupt per-CPU state across the whole kernel.
- The named-address-space and fallback asm paths must stay semantically aligned, or behavior will diverge across toolchains/configurations.

## Test/Build Signals
- Coverage should include SMP and UP builds, 32-bit and 64-bit x86, and toolchains with and without `CONFIG_CC_HAS_NAMED_AS`.
- Regressions usually show up as inexplicable corruption in unrelated per-CPU users like preemption, interrupts, or scheduler accounting.
- This header contains inline assembly or alternatives machinery, so objtool/assembler coverage matters in addition to C compilation.
- The file is large and macro-dense, so transitive compile coverage from dependent arch/x86 objects is a stronger signal than isolated syntax checks.
