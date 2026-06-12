# Research: sources/linux/arch/arm64/include/asm/assembler.h

## Purpose
This is the main arm64 assembly utility header. It centralizes register aliases, barrier helpers, PC-relative symbol accessors, per-CPU helpers, cache and MMU maintenance macros, stack-frame helpers, mitigation sequences, and other low-level building blocks used throughout arm64 assembly code.

## Important APIs/Data Structures
- Basic helpers include `disable_daif`, `save_and_disable_irq`, `ventry`, `adr_l`, `ldr_l`, `str_l`, `get_current_task`, and `mov_q`.
- Per-CPU and CPU-feature helpers include `get_this_cpu_offset`, `adr_this_cpu`, `read_ctr`, `dcache_line_size`, and `icache_line_size`.
- Memory-management helpers include `load_ttbr1`, `break_before_make_ttbr_switch`, `phys_to_ttbr`, `phys_to_pte`, `dcache_by_line_op`, and `invalidate_icache_by_line`.
- Function-frame helpers include `frame_push` and `frame_pop`.
- Mitigation and feature helpers include `sb`, `emit_aarch64_feature_1_and`, `mitigate_spectre_bhb_loop`, `__mitigate_spectre_bhb_fw`, and `mitigate_spectre_bhb_clear_insn`.

## Control Flow
- Many macros are straight-line code generation utilities, but several contain feature-dependent branches using the alternative framework, such as `sb`, `get_this_cpu_offset`, `read_ctr`, and speculative execution mitigations.
- Frame helpers track internal assembler state to prevent nested `frame_push`/`frame_pop` misuse and to compute local stack offsets.
- Cache-maintenance macros loop over address ranges and optionally emit exception-table fixups when used on faultable addresses.
- MMU-related helpers carefully sequence TTBR updates, TLB invalidation, and barriers to preserve architecture guarantees.

## Dependencies
- Pulls in nearly every core low-level arm64 assembler dependency: alternatives, bug/extable helpers, generated offsets, cpufeature/cputype data, page-table definitions, ptrace layout, and thread info.
- Assumes inclusion from assembly only.

## Integration Points
- Used across the arm64 architecture, including exception vectors, crypto assembly, MMU code, KVM, uaccess, and mitigation code.
- Acts as the common macro ABI that other assembly headers such as `asm-uaccess.h` and `asm_pointer_auth.h` build on.
- Also emits GNU property notes for BTI/PAC when relevant.

## Risks
- This file is foundational infrastructure; subtle changes can affect unrelated subsystems across the whole architecture.
- Many macros encode security or correctness barriers, so removing an `isb`, `dsb`, or alternative gate can have architecture-wide consequences.
- Internal stateful macros such as frame handling are easy to misuse if extended without preserving invariants.

## Test/Build Signals
- Build coverage is extremely broad because many arm64 assembly files include this header.
- Failures can manifest at assembly time, link time, or as low-level runtime bugs in interrupts, MMU transitions, cache maintenance, or mitigations.
- Successful boot across varied CPUs is a practical validation signal because feature alternatives and errata paths are exercised early.
