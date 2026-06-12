# Research: sources/linux/arch/riscv/kernel/vendor_extensions/thead_hwprobe.c

## Purpose
Exposes T-Head vendor extension state through the hwprobe ABI.

## Important APIs/Data Structures
- `hwprobe_isa_vendor_ext_thead_0(...)`: handler for T-Head hwprobe extension group 0.
- Uses `VENDOR_EXTENSION_SUPPORTED(...)` with `VENDOR_EXT_KEY(XTHEADVECTOR)`.

## Control Flow
- Delegates evaluation to the shared vendor-hwprobe helper, using the T-Head per-hart ISA bitmap table.

## Dependencies
- Depends on `thead.c` for bitmap storage.
- Uses generic hwprobe and T-Head vendor UAPI headers.

## Integration Points
- Couples the kernel’s internal T-Head extension bitmap with the user-space hwprobe contract.
- Reflects the effect of `disable_xtheadvector()`, because it reads the same bitmap set.

## Risks
- User-visible results can silently change if another path clears the shared bitmap state.
- The macro-based helper hides behavior details, making correctness sensitive to shared helper changes.

## Test/Build Signals
- Built only when T-Head vendor extension support is enabled.
- Runtime hwprobe output is the key verification signal.
