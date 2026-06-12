# Research: sources/linux/arch/arm64/kernel/vmcore_info.c

## Purpose
- Publishes arm64-specific layout and feature metadata into vmcoreinfo for crash dump consumers.

## Important APIs/Data Structures
- `arch_crash_save_vmcoreinfo()` appends address-space constants and feature-dependent values.
- `get_tcr_el1_t1sz()` extracts the live `TCR_EL1.T1SZ` field.
- Emits values such as `MODULES_VADDR`, `VMALLOC_END`, `VMEMMAP_*`, `kimage_voffset`, `PHYS_OFFSET`, `KERNELOFFSET`, and `KERNELPACMASK`.

## Control Flow
- Reads current system registers and kernel constants, then appends formatted strings/numbers to the global vmcoreinfo buffer.

## Dependencies
- Depends on vmcoreinfo infrastructure, arm64 memory-layout constants, KASLR offset reporting, and pointer-auth capability helpers.

## Integration Points
- Consumed by kdump/crash analysis tools to reconstruct arm64 virtual/physical address translation and PAC masking behavior from a vmcore.

## Risks
- Crash dump tooling relies on these values being precise; stale or incorrect metadata makes postmortem analysis unreliable.
- `VMCOREINFO_NUMBER()` uses decimal formatting while several appended values are explicitly hex, so format intent matters.

## Test/Build Signals
- The function is entirely metadata-oriented; validation usually comes from vmcoreinfo inspection and crash-tool compatibility.
- Conditional PAC mask emission based on `system_supports_address_auth()` is a direct feature-presence signal.
