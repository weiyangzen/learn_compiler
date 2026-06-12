# Research: sources/linux/arch/x86/include/asm/posted_intr.h

## Purpose
Defines the x86 posted-interrupt descriptor format and the helper operations used to harvest, test, and manipulate posted MSI or virtualization interrupt state.

## Important APIs/Data Structures
- `struct pi_desc` is the core hardware-visible 64-byte descriptor containing the PIR bitmap, notification vector, destination, and suppression/outstanding bits.
- `pi_harvest_pir()` is the key software fast path: it first snapshots all PIR words, checks whether anything is pending, and only then issues `arch_xchg()` clears for the non-zero words to reduce IOMMU/cache contention.
- The `pi_test_and_*`, `pi_set_*`, `pi_clear_*`, and `pi_test_*` helpers wrap atomic bit operations on the `control` word and PIR bitmap.
- `pi_pending_this_cpu()` and `intel_posted_msi_init()` expose the per-CPU posted-MSI path when `CONFIG_X86_POSTED_MSI` is enabled.

## Control Flow
The main algorithm is in `pi_harvest_pir()`: copy first, aggregate whether anything is set, then clear only the populated words. The rest of the helpers are thin atomic/non-atomic wrappers that let higher-level interrupt code manipulate descriptor state without open-coding bit offsets.

## Dependencies
- Includes: `<asm/cmpxchg.h>`, `<asm/rwonce.h>`, `<asm/irq_vectors.h>`, `<linux/bitmap.h>`.
- Configuration gates visible in this header: `CONFIG_X86_POSTED_MSI`.
- Externally supplied state or entry points referenced directly: `extern void intel_posted_msi_init(void)`.
- Named types declared locally include `struct pi_desc`, `struct pi_desc`.
- Callable surface visible from this header includes `test_and_set_bit`, `test_and_clear_bit`, `test_and_clear_bit`, `test_and_set_bit`, `bitmap_empty`, `set_bit`, `set_bit`, `clear_bit`, `clear_bit`, `test_bit`, ....

## Integration Points
- Consumed by KVM posted-interrupt handling, posted MSI delivery, and any x86 code that moves interrupts between PIR and virtual interrupt state.
- Depends on atomic bitops, per-CPU descriptors, and x86 interrupt vector constants.

## Risks
- The cacheline-layout and access-order comments are operational guidance. Reordering reads/xchgs can measurably hurt posted-interrupt performance and contention behavior.
- The descriptor is hardware-visible, so field layout or alignment changes would break IOMMU/virtualization expectations.

## Test/Build Signals
- Coverage should include virtualization or posted-MSI builds that exercise PIR harvesting and control-bit transitions.
