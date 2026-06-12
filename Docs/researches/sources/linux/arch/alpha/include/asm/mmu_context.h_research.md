# Research: sources/linux/arch/alpha/include/asm/mmu_context.h

## Purpose
This header implements Alpha MMU-context management: ASN allocation, PCB reload support, context initialization, and switch/activate hooks used during task address-space changes.

## Important APIs/data structures
- `__reload_thread(struct pcb_struct *pcb)`: PAL `swpctx` wrapper that reloads thread context from a PCB physical address.
- ASN constants and macros: `EV4_MAX_ASN`, `EV5_MAX_ASN`, `EV6_MAX_ASN`, `MAX_ASN`, `cpu_last_asn`, `WIDTH_HARDWARE_ASN`, `ASN_FIRST_VERSION`, `HARDWARE_ASN_MASK`.
- `__get_new_mm_context(mm, cpu)`: allocates or rolls ASN versions, invalidating user TLBs with `tbiap()` when the hardware ASN space wraps.
- `ev5_switch_mm`, `ev5_activate_mm`, `switch_mm`, `activate_mm`.
- `__load_new_mm_context(mm)` declaration and `do_page_fault(...)` declaration.
- `check_mmu_context()` for SMP deferred ASN handling.
- `init_new_context()` and `enter_lazy_tlb()`.

## Control flow
Context switching reads the CPU’s current ASN/version, compares it against `next_mm->context[cpu]`, and allocates a new context if the version is stale. On wraparound, `__get_new_mm_context()` invalidates all user TLB entries and advances the ASN version namespace. `ev5_switch_mm()` stores the hardware ASN into the next thread’s PCB unconditionally, and on SMP uses `asn_lock`/`need_new_asn` flags to coordinate with deferred context invalidation. `init_new_context()` zeros all CPU context slots and precomputes the PCB page-table base for non-current tasks.

## Dependencies
- `linux/mm_types.h`, `linux/sched.h`, `asm/machvec.h`, `asm/compiler.h`, `asm/io.h`, `asm/smp.h`, and generic MM hooks/context support.
- Thread-info PCB layout and PAL instruction constants.

## Integration points
- Central to Alpha context-switch, TLB, page-fault, and icache user-flush behavior.
- Works with `asm/cacheflush.h` and platform-dependent `MAX_ASN` from the machine vector.

## Risks
- ASN versioning is subtle; stale contexts or missed TLB invalidations would cause cross-address-space corruption.
- SMP bookkeeping (`asn_lock`, `need_new_asn`) introduces race sensitivity.
- The code assumes EV5/EV6-style ASN semantics and special-cases EV4 limitations only through constants/comments.

## Test/build signals
- Build signal is successful MM/TLB code compilation for Alpha.
- Runtime signals include correct context switching, lack of stale translations, and reliable page-fault handling under SMP load.
