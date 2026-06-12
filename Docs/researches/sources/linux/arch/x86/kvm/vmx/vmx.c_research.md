# Research: sources/linux/arch/x86/kvm/vmx/vmx.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_7eda9a3e4b25_0001: lines 1-8867
- chunk_f03d9f7973ee_0002: lines 8868-8879

## Synthesized Findings

### chunk_7eda9a3e4b25_0001 lines 1-8867

# Chunk Research: chunk_7eda9a3e4b25_0001

Source: `sources/linux/arch/x86/kvm/vmx/vmx.c`
Line range: 1-8867

## Scope

This chunk covers effectively all of Intel VMX support for KVM in this file, from module parameters and VMX capability discovery through VMCS allocation, vCPU setup/reset, guest/host state switching, VM entry/exit, exit dispatch, APICv/PML/PT/PMU/SMM support, and hardware/module initialization. The requested range stops at line 8867; only the last few lines of `vmx_init()` after per-CPU posted-interrupt initialization are outside the source file tail, and they are visible in the same function body.

## Public and Cross-File APIs

- Module parameters exposed by this chunk include `vpid`, `vnmi`, `flexpriority`, `ept`, `unrestricted_guest`, `eptad`, `cet`, `emulate_invalid_guest_state`, `fasteoi`, `enable_apicv`, `enable_ipiv`, `enable_device_posted_irqs`, `nested`, `pml`, `error_on_inconsistent_vmcs_config`, `dump_invalid_vmcs`, `preemption_timer`, `allow_smaller_maxphyaddr`, `enable_mediated_pmu`, `ple_*`, `pt_mode`, `enlightened_vmcs`, and `vmentry_l1d_flush`.
- VMX lifecycle APIs provided to the broader KVM x86/VT layer include `vmx_init()`, `vmx_exit()`, `vmx_hardware_setup()`, `vmx_hardware_unsetup()`, `vmx_check_processor_compat()`, `vmx_enable_virtualization_cpu()`, `vmx_disable_virtualization_cpu()`, `vmx_vm_init()`, and `vmx_vm_destroy()`.
- vCPU lifecycle and scheduling APIs include `vmx_vcpu_precreate()`, `vmx_vcpu_create()`, `vmx_vcpu_free()`, `vmx_vcpu_reset()`, `vmx_vcpu_load()`, `vmx_vcpu_put()`, `vmx_vcpu_run()`, `vmx_vcpu_pre_run()`, `vmx_migrate_timers()`, and lower-level VMCS helpers such as `alloc_vmcs_cpu()`, `alloc_loaded_vmcs()`, `free_loaded_vmcs()`, `vmx_vcpu_load_vmcs()`, `vmx_load_vmcs01()`, and `vmx_put_vmcs01()`.
- Guest state APIs include `vmx_get_msr()`, `vmx_set_msr()`, `vmx_get_feature_msr()`, `vmx_set_efer()`, `vmx_cache_reg()`, `vmx_get_rflags()`, `vmx_set_rflags()`, `vmx_get_if_flag()`, `vmx_get_interrupt_shadow()`, `vmx_set_interrupt_shadow()`, `vmx_get_segment()`, `vmx_set_segment()`, `vmx_get_segment_base()`, `vmx_get_cpl()`, `vmx_get_cpl_no_cache()`, `vmx_get_idt()`, `vmx_set_idt()`, `vmx_get_gdt()`, `vmx_set_gdt()`, `vmx_get_cs_db_l_bits()`, `vmx_is_valid_cr0()`, `vmx_set_cr0()`, `vmx_is_valid_cr4()`, and `vmx_set_cr4()`.
- Interrupt/event APIs include `vmx_update_exception_bitmap()`, `vmx_inject_exception()`, `vmx_enable_irq_window()`, `vmx_enable_nmi_window()`, `vmx_inject_irq()`, `vmx_inject_nmi()`, `vmx_get_nmi_mask()`, `vmx_set_nmi_mask()`, `vmx_nmi_blocked()`, `vmx_nmi_allowed()`, `vmx_interrupt_blocked()`, `vmx_interrupt_allowed()`, `vmx_cancel_injection()`, `vmx_sync_pir_to_irr()`, `vmx_deliver_interrupt()`, and `vmx_load_eoi_exitmap()`.
- MMU/TLB/EPT APIs include `vmx_flush_tlb_all()`, `vmx_flush_tlb_current()`, `vmx_flush_tlb_gva()`, `vmx_flush_tlb_guest()`, `vmx_load_mmu_pgd()`, `vmx_ept_load_pdptrs()`, `ept_save_pdptrs()`, `vmx_get_mt_mask()`, `vmx_update_cpu_dirty_logging()`, and `vmx_get_untagged_addr()`.
- Nested virtualization APIs are both consumed and surfaced: this file exposes nested-capable behavior in VMX MSR handling, intercept checks, VMCS01/VMCS02 switching, SMM transitions, and exit reflection, while relying on `nested_vmx_*` and `get_vmcs12()` helpers from `nested.c`, `vmcs12.h`, and related VMX files.
- Diagnostics and entry/exit metadata APIs include `vmx_get_exit_info()`, `vmx_get_entry_info()`, `dump_vmcs()`, `vmx_patch_hypercall()`, `vmx_has_emulated_msr()`, `vmx_check_intercept()`, and VMX instruction error reporting helpers.

## Control Flow

Initialization starts in `vmx_init()`. It verifies VMX support, initializes Hyper-V enlightened VMCS support when available, calculates reference VMCS controls and capabilities with `setup_vmcs_config()`, registers Intel VMX as the KVM x86 vendor through `kvm_x86_vendor_init()`, sets up L1D flush mitigation state, initializes per-CPU loaded-VMCS lists and posted-interrupt state, and validates VMCS12 offsets. `vmx_hardware_setup()` performs the larger hardware policy pass after common KVM x86 init: it records the host IDT base, registers user-return MSRs, gates EPT/VPID/URG/APICv/PML/PT/CET/SGX/PMU capabilities, configures MMU masks and TSC scaling caps, wires Hyper-V remote TLB flush callbacks, sets CPU-visible guest CPUID capabilities, initializes nested VMX support, and installs posted-interrupt wakeup handling.

VM creation uses `vmx_vm_init()` to apply PLE policy, emit L1TF warnings, and publish PML dirty-log sizing. `vmx_vcpu_precreate()` allocates the IPI virtualization PID table when needed. `vmx_vcpu_create()` allocates a VPID, optional PML page, VMCS01, optional APIC access page and identity map for restricted real mode, optional #VE info page, eVMCS MSR bitmap hints, and IPIV PID-table entries. Reset proceeds through `__vmx_vcpu_reset()` and `vmx_vcpu_reset()`: `init_vmcs()` initializes controls, MSR autoload/store areas, host constants, APICv fields, PLE, PML, EPT/VPID fields, debug controls, PAT/RTIT/CET/ENCLS state, and user-return MSRs; reset then writes architectural reset segment/control/event state and requests APIC page reload.

Scheduling loads the VMCS with `vmx_vcpu_load_vmcs()`, which VMCLEARs stale CPU ownership, links the VMCS into the per-CPU loaded list, VMPTRLDs it as current, updates host TSS/GDT/SYSENTER fields for the target CPU, and requests TLB flush after CPU migration. `vmx_prepare_switch_to_guest()` loads user-return MSRs, syncs shadow VMCS12 when needed, snapshots host FS/GS/LDT/segment state, and installs guest kernel GS base. `vmx_prepare_switch_to_host()` restores host segment/MSR state and marks guest state unloaded. Nested execution temporarily switches between VMCS01 and VMCS02 with guard-based helpers.

The main run loop is `vmx_vcpu_run()`. It refuses direct VM entry if emulation is required, writes dirty RIP/RSP, reloads debug state, refreshes host CR3/CR4 immediately before entry, clears interrupt shadow for guest single-step, enters Intel PT guest mode, programs perf MSR switching and LBR pass-through, updates the VMX preemption timer or sends a reschedule IPI for forced exit, waits for LAPIC timer expiry, and then calls `vmx_vcpu_enter_exit()`. The noinstr entry wrapper performs L1D and buffer-clearing mitigation transitions, syncs CR2, calls `__vmx_vcpu_run()`, records VM-exit reason/vectoring info, handles NMI while still in the irqoff path, and exits guest state. After return, the run loop updates eVMCS clean fields, restores host debug controls, exits PT guest mode, resolves nested run-pending state, marks VMCS launched, refreshes PMU global control, recovers NMI blocking, completes partially delivered events, and attempts a fast-path exit handler.

Slow exit handling goes through `vmx_handle_exit()` and `__vmx_handle_exit()`. The handler flushes PML buffers for L1, rejects impossible nested-run-pending states, marks nested VMCS12-backed pages dirty on L2 exit, synthesizes nested triple faults for invalid L2 state, reflects exits to L1 when requested, runs invalid-state emulation when VM entry cannot proceed, handles failed VM entry/VM instruction errors, detects problematic event vectoring, manages software virtual-NMI blocking, applies retpoline-specialized direct handlers for hot exits, and dispatches through `kvm_vmx_exit_handlers[]`. Exit handlers cover exception/NMI, external interrupt, triple fault, I/O, CR/DR access, CPUID, MSR read/write including immediate forms, interrupt/NMI windows, HLT, INVD/WBINVD, INVLPG, RDPMC, hypercall, VMX instructions, APIC access/write/EOI, task switch, EPT violation/misconfig, PAUSE, MWAIT/MONITOR, INVPCID, PML full, preemption timer, ENCLS, bus-lock exits, notify exits, and TDX instruction exits. Bus-lock exits are converted to userspace notification after the normal handler path.

Event injection and completion are split across pre-entry and post-exit code. `vmx_inject_exception()`, `vmx_inject_irq()`, and `vmx_inject_nmi()` write `VM_ENTRY_INTR_INFO_FIELD` and related instruction/error-code fields, with special real-mode injection when VM86 real-mode emulation is active. `vmx_complete_interrupts()` and `vmx_cancel_injection()` requeue partially delivered exceptions/interrupts based on IDT-vectoring or VM-entry fields. `vmx_recover_nmi_blocking()` handles hardware and software virtual-NMI blocked state after exits, including IRET fault errata workarounds.

## State and Data Structures

- Global capability/policy state is held in `vmcs_config`, `vmx_capability`, `vmx_lbr_caps`, `enable_*` module variables, PLE tunables, `pt_mode`, `cpu_preemption_timer_multi`, L1TF mitigation static keys, `host_idt_base`, and the global VPID bitmap protected by `vmx_vpid_lock`.
- Per-CPU state includes `current_vmcs` and `loaded_vmcss_on_cpu`. Loaded VMCS ownership is synchronized with `loaded_vmcs->cpu`, per-CPU lists, `smp_wmb()` in `__loaded_vmcs_clear()`, and `smp_rmb()` in `vmx_vcpu_load_vmcs()`.
- Per-vCPU VMX state in `struct vcpu_vmx` includes VMCS01/VMCS02 selection, VPID, PML page, #VE info page, MSR autoload/autostore lists, guest user-return MSR cache, PT descriptor, nested VMX state, real-mode segment cache, segment field cache, host/guest GS MSR caches, SPEC_CTRL, UMWAIT control, PLE window, Hyper-V timer deadline, posted-interrupt descriptor, and flags such as `emulation_required`, `guest_uret_msrs_loaded`, `fail`, and `disable_fb_clear`.
- VMCS state is the central hardware state store. This chunk reads/writes guest control registers, segment selectors/bases/limits/access rights, descriptor tables, SYSENTER MSRs, PAT/EFER/PERF/CET/RTIT/BNDCFGS fields, host selectors/bases/control registers/RIP/RSP, execution controls, exception bitmap, page-fault masks, APICv fields, posted interrupt descriptors, PML fields, EPTP, VPID, TSC offset/multiplier, VM-entry fields, VM-exit fields, and MSR load/store areas.
- Dirty/lazy register state is coordinated with KVM common caches. `vmx_cache_reg()` imports VMCS state into `vcpu->arch`, while `vmx_vcpu_run()` writes dirty RIP/RSP and clears `regs_dirty`. Segment cache invalidation is explicit via `vmx_segment_cache_clear()` around VMCS writes.
- Nested state crosses VMCS01/VMCS02 and VMCS12. This file reads VMCS12 controls to determine exception/MSR/CR/IO/intercept behavior, updates VMCS12 guest MSR fields when nested controls request save/load semantics, marks VMCS12-related mapped pages dirty after L2 execution, and uses nested helpers to enter/exit/refelect nested VMX.

## Dependencies

- Hardware-facing dependencies include VMX instructions and VMCS helpers from `vmcs.h`, VMX capability and control MSRs, EPT/VPID/INVEPT/INVVPID support, APICv/PID, VMX preemption timer, PT, SGX/ENCLS exiting, CET, PML, TSC scaling, bus-lock detection, notify VM exit, and optional eVMCS under Hyper-V.
- KVM common x86 dependencies include CPUID policy, MSR common handlers, emulator intercepts, MMU roots/SPTE/EPT helpers, LAPIC/APICv operations, PMU/LBR/PEBS mediation, SMM state, dirty logging, async page fault handling, debug register management, guest FPU/XFD handling, machine-check handling, KVM requests, userspace `kvm_run` exits, and vendor operation tables in `vt_x86_ops` and `vt_init_ops`.
- Nested VMX dependencies are substantial: `nested_vmx_hardware_setup()`, `nested_vmx_setup_ctls_msrs()`, `nested_vmx_reflect_vmexit()`, `nested_vmx_vmexit()`, `nested_vmx_enter_non_root_mode()`, nested MSR/control validation helpers, VMCS12 accessor helpers, nested MSR/IO bitmap checks, eVMCS filtering/sanitization, and nested posted-interrupt delivery are all external to this chunk.
- Hyper-V dependencies include `ms_hyperv`, VP assist pages, partition assist pages, enlightened VMCS structures, eVMCS clean-field conventions, and Hyper-V remote TLB flush hooks.
- Security mitigation dependencies include L1TF global mitigation state, `kvm_get_cpu_l1tf_flush_l1d()`, CPU buffer clear features, `MSR_IA32_MCU_OPT_CTRL`, SPEC_CTRL/IBRS handling, split-lock detection, MDS/TAA/FB_CLEAR arch capabilities, and `barrier_nospec()`.

## Risks and Edge Cases

- VMCS ownership and CPU migration are concurrency-sensitive. The per-CPU loaded-VMCS list relies on memory barriers between `__loaded_vmcs_clear()` and `vmx_vcpu_load_vmcs()`; mistakes can leave a VMCS linked on two CPUs or VMCLEAR the wrong current VMCS.
- Invalid guest state handling is deliberately split between unrestricted guest, VM86 real-mode emulation, and nested L2 behavior. Bugs can cause failed VM entries, incorrect emulation, or wrong nested triple-fault synthesis, especially after userspace or SMM restores synthetic state.
- MSR virtualization is highly stateful. User-return MSRs, VMX autoload/store MSRs, MSR bitmaps, PMU pass-through, PT MSRs, SPEC_CTRL pass-through, XFD write interception, and nested/eVMCS bitmap recalculation must remain consistent or guests can see wrong MSR values or bypass required exits.
- Event delivery is fragile around IDT-vectoring, NMI blocking, IRET faults, software virtual NMI, machine checks, SGX enclave exits, and event requeueing. Incorrect handling can lose exceptions/interrupts, cause double injection, or break nested L1 exit semantics.
- EPT/PML dirty tracking has hidden hardware writes. PML is disallowed for L2, and VMCS12-backed pages that hardware can write through host physical addresses are marked dirty on every L2 exit to avoid migration/dirty-log corruption.
- VMX preemption timer usage depends on CPU errata, TSC frequency, TSC scaling, timer shift, and L2 semantics. The fast path assumes most timer exits are L1 guest-timer or forced-exit events; L2 timer expiration intentionally falls back to slow handling.
- APICv/IPIV/x2APIC behavior depends on LAPIC in-kernel state, APICv inhibition, posted-interrupt descriptors, PID tables, MSR bitmap mode, and nested interrupt controls. Transitions between xAPIC/x2APIC and APICv active/inactive require TLB flushes or event requests in selected cases.
- Hyper-V eVMCS changes the VMCS backing layout and clean-field protocol. The file sanitizes controls and manually invalidates eVMCS clean fields for MSR bitmap updates; any missed dirty marking could produce stale L0 behavior.
- Security mitigation paths run in entry/exit-adjacent code. L1D flush, FB_CLEAR_DIS toggling, SPEC_CTRL restore, CR2 sync, and NMI/interrupt irqoff handling are in noinstr or near-noinstr contexts where instrumentation and ordering constraints matter.
- Capability gating mutates module-global knobs during hardware setup, e.g. disabling EPT disables unrestricted guest and PML, disabling APICv nulls callbacks, disabling preemption timer nulls timer ops, and shadow paging forces `allow_smaller_maxphyaddr`. External code must treat post-setup globals as final policy, not raw module-param values.

## Unresolved Cross-Chunk References

- `__vmx_vcpu_run()` is the low-level assembly VM-entry/exit routine used by `vmx_vcpu_enter_exit()` and is not defined in this chunk.
- The definitions of `struct vcpu_vmx`, `struct loaded_vmcs`, VMCS accessor helpers, control shadow helpers, and many `cpu_has_vmx_*()` predicates are in VMX headers or adjacent VMX source files.
- Nested VMX correctness depends on external nested code for VMCS12 validation, VMCS02 preparation, VMX instruction handlers, VM-exit reflection, nested posted interrupts, nested MSR bitmap merging, SMM restore checks, and eVMCS filtering.
- Common KVM x86 code supplies most architectural validation and emulation: `kvm_set_cr0()`, `kvm_set_cr4()`, `kvm_emulate_instruction()`, `kvm_mmu_page_fault()`, `kvm_handle_page_fault()`, `kvm_requeue_exception()`, LAPIC helpers, PMU helpers, MSR common handlers, and userspace exit preparation.
- Hardware setup depends on `vt_x86_ops` and `vt_init_ops` definitions outside this file. This chunk mutates several callbacks conditionally, but the full operation table and call sites are elsewhere.
- SGX-specific ENCLS bitmap handling and `handle_encls()` under `CONFIG_X86_SGX_KVM` are external; this chunk only provides the non-SGX fallback and calls SGX setup/update helpers.
- The requested range ends at line 8867 inside the final `vmx_init()` tail. The file has 8879 lines; the final visible function cleanup/return tail is just outside the requested boundary and should be checked by the merge worker for exact end-of-file coverage.


### chunk_f03d9f7973ee_0002 lines 8868-8879

# Chunk Research: chunk_f03d9f7973ee_0002

Source: `sources/linux/arch/x86/kvm/vmx/vmx.c`
Line range: 8868-8879

## Scope

This chunk is the final tail of `vmx_init()`. It covers the body of a per-possible-CPU initialization loop, the final nested-VMX VMCS12 offset check, the successful return path, and the `err_l1d_flush` unwind label used when the preceding `vmx_setup_l1d_flush()` step fails.

## APIs and Symbols

- `per_cpu(loaded_vmcss_on_cpu, cpu)` addresses the per-CPU `struct list_head` that tracks VMCS objects loaded on each CPU. The list itself is declared earlier in this file as `static DEFINE_PER_CPU(struct list_head, loaded_vmcss_on_cpu)`.
- `pi_init_cpu(cpu)` is a VMX posted-interrupt initializer declared in `posted_intr.h` and defined in `posted_intr.c`. It initializes the per-CPU posted-interrupt wakeup vCPU list and its raw spinlock.
- `vmx_check_vmcs12_offsets()` is an inline helper from `vmcs12.h`. It uses `ASSERT_STRUCT_OFFSET()` through `CHECK_OFFSET()` to validate that `struct vmcs12` field offsets match the nested VMX save/restore ABI.
- `kvm_x86_vendor_exit()` is the common x86 KVM vendor cleanup hook. In this chunk it is called only from the `err_l1d_flush` label.

## Control Flow

- Execution enters this chunk after `kvm_x86_vendor_init(&vt_init_ops)` has succeeded and `vmx_setup_l1d_flush()` has returned success.
- For each possible CPU, the loop initializes the `loaded_vmcss_on_cpu` list head before calling `pi_init_cpu(cpu)`.
- After per-CPU setup, `vmx_check_vmcs12_offsets()` performs VMCS12 layout assertions.
- If all setup reaches this point, `vmx_init()` returns `0`.
- The `err_l1d_flush` label is the failure path for the immediately preceding L1D-flush setup step. It calls `kvm_x86_vendor_exit()` and returns the previously stored error code `r`.

## State and Side Effects

- Initializes the per-CPU `loaded_vmcss_on_cpu` list heads for all possible CPUs. Later VMX paths add `loaded_vmcs` entries to these lists during vCPU VMCS loading and iterate them during emergency virtualization disable and VMCS clearing.
- Initializes posted-interrupt per-CPU state through `pi_init_cpu(cpu)`, including the `wakeup_vcpus_on_cpu` list and `wakeup_vcpus_on_cpu_lock`.
- Validates VMCS12 offset invariants at init time. This does not mutate runtime VMX state, but it can trigger an assertion failure depending on build/debug configuration if the nested VMX ABI layout changed unexpectedly.
- On L1D-flush setup failure, unwinds the common vendor initialization done earlier by calling `kvm_x86_vendor_exit()`.

## Dependencies

- Depends on successful earlier VMX capability parsing and `kvm_x86_vendor_init()` before this chunk runs.
- Depends on `vmx_setup_l1d_flush()` having succeeded before per-CPU list and posted-interrupt initialization occur.
- Depends on Linux per-CPU infrastructure and list APIs: `per_cpu()`, `for_each_possible_cpu()` from the previous line, and `INIT_LIST_HEAD()`.
- Depends on posted-interrupt support code in `arch/x86/kvm/vmx/posted_intr.c` for `pi_init_cpu()`.
- Depends on the nested VMX ABI definition in `arch/x86/kvm/vmx/vmcs12.h` for `vmx_check_vmcs12_offsets()`.
- Depends on common KVM x86 vendor lifecycle code in `arch/x86/kvm/x86.c` for `kvm_x86_vendor_exit()`.

## Risks and Edge Cases

- Ordering matters: `loaded_vmcss_on_cpu` must be initialized before later VMX code can add or iterate per-CPU loaded VMCS entries. A missed CPU would risk list corruption or invalid traversal on CPU-specific VMX teardown/emergency paths.
- The loop uses possible CPUs rather than online CPUs, so state is prepared for CPUs that may come online later. This is appropriate for per-CPU init, but it relies on `pi_init_cpu()` being safe for all possible CPU IDs during `__init`.
- The failure label only unwinds `kvm_x86_vendor_init()`. The comment immediately before earlier VMCS/eVMCS setup says those earlier steps do not need unwinding, and this chunk relies on that contract.
- No cleanup is visible in this chunk for partially initialized per-CPU lists or posted-interrupt state because the only error label shown is reached before the loop. If future code adds a failing step after line 8872, it would need to consider whether these per-CPU initializations require explicit unwind.
- `vmx_check_vmcs12_offsets()` protects a userspace-visible nested-state ABI. Offset changes in `struct vmcs12` are high-risk because save/restore compatibility depends on stable layout.

## Unresolved Cross-Chunk References

- The opening of `vmx_init()` and the setup calls before line 8868 are outside this chunk. They define the exact preconditions for reaching this path, especially VMX support checks, eVMCS setup, VMCS capability parsing, vendor initialization, and L1D-flush setup.
- The `for_each_possible_cpu(cpu)` loop header is outside the requested range at line 8866, so the loop construct is inferred from immediate surrounding context.
- The definitions and full behavior of `pi_init_cpu()`, `vmx_check_vmcs12_offsets()`, `vmx_setup_l1d_flush()`, and `kvm_x86_vendor_exit()` are outside this chunk and should be covered by their own source chunks.
- The normal module exit path `vmx_exit()` is outside this chunk. It is relevant because it performs `vmx_cleanup_l1d_flush()` and `kvm_x86_vendor_exit()` for successful init, whereas this chunk only shows the error cleanup path.

