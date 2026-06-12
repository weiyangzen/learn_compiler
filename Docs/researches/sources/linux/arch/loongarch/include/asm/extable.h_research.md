# Research: sources/linux/arch/loongarch/include/asm/extable.h

## Purpose
Defines the LoongArch-side contract for exception table layout and fixups. The file comment highlights the exception table consists of pairs of relative offsets: the first is the relative offset to an instruction that is allowed to fault, and the second is the relative offset at which the program should continue. no registers are modified, so it is entirely up to the.

## Important APIs/Data Structures
- macros/constants: ARCH_HAS_RELATIVE_EXTABLE, swap_ex_entry_fixup
- structs: exception_table_entry
- functions/hooks: ex_handler_bpf, fixup_exception

## Control Flow
Control flow is mostly inline or deferred through helper declarations such as ex_handler_bpf, fixup_exception. The header defines the sequencing rules and leaves the heavyweight implementation to architecture C or assembly code.

## Dependencies
- configuration toggles referenced directly: CONFIG_BPF_JIT

## Integration Points
Integrated wherever generic kernel code needs a LoongArch-specific specialization. In practice these headers are consumed by architecture startup, scheduler, MM, tracing, driver, and low-level runtime code.

## Risks
This header is reused widely enough that a local-looking change can ripple into many call sites. The main risk is ABI drift between the declared contract here and the architecture code that implements it.

## Test/Build Signals
Build coverage depends on configuration such as CONFIG_BPF_JIT. The practical signal is that LoongArch kernels compile cleanly with those options on and the related runtime path executes without architecture-specific warnings.
