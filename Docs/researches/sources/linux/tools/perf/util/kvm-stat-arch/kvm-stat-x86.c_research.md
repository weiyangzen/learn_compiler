# Research: sources/linux/tools/perf/util/kvm-stat-arch/kvm-stat-x86.c

## Purpose
Implements x86 KVM stat support for VM exits and emulated MMIO, PIO, and MSR access events, plus Intel-specific default event adjustment.

## Important APIs/Data Structures
Defines VMX and SVM exit reason tables from x86 UAPI headers, event ops for `vmexit`, `mmio`, `ioport`, and `msr`, tracepoint list `kvm_entry`, `kvm_exit`, `kvm_mmio`, `kvm_pio`, `kvm_msr`, skip event `HLT`, and `__kvm_add_default_arch_event_x86()`.

## Control Flow
VM-exit uses generic kvm exit/entry begin/end and decode. MMIO measures read as kvm_exit to kvm_mmio read and write as kvm_mmio write to kvm_entry, with key `gpa` plus read/write type. PIO and MSR begin on their respective tracepoints and end at kvm_entry, decoding port or ECX plus direction. ISA init chooses VMX for Intel and SVM for AMD/Hygon. On Intel, default event injection adds plain `cycles` if the user did not specify `-e` or `--pfm-events`.

## Dependencies
Depends on x86 SVM/VMX/KVM UAPI headers, evsel/env helpers, subcmd parse-options, and generic KVM stat infrastructure.

## Integration Points
Selected by generic dispatch for `EM_X86_64` and `EM_386`. Provides the richest set of registered KVM stat event categories among the listed architectures.

## Risks
Tracepoint field names (`exit_reason`, `gpa`, `type`, `port`, `rw`, `ecx`, `write`) are ABI dependencies. CPU vendor parsing controls exit table selection and can fail on unfamiliar vendors. Default event injection mutates argv and relies on caller ownership. MMIO timing semantics differ by read/write direction and are easy to regress.

## Test/Build Signals
Build requires x86 UAPI constants. Runtime signals include VMX/SVM ISA selection, named VM exits, HLT skipping, and working `perf kvm stat -e mmio/ioport/msr` reports. Intel default-event tests should confirm `cycles` is added only when no event was requested.
