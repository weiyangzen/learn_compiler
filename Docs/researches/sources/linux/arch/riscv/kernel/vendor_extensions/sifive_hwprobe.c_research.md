# Research: sources/linux/arch/riscv/kernel/vendor_extensions/sifive_hwprobe.c

## Purpose
Maps the internal SiFive vendor-extension bitmaps to hwprobe-visible capability keys.

## Important APIs/Data Structures
- `hwprobe_isa_vendor_ext_sifive_0(...)`: one hwprobe handler for SiFive vendor extension group 0.
- `VENDOR_EXTENSION_SUPPORTED(...)`: shared macro that evaluates per-hart ISA bitmaps.
- Uses the SiFive per-hart bitmap table from `riscv_isa_vendor_ext_list_sifive`.

## Control Flow
- The handler invokes `VENDOR_EXTENSION_SUPPORTED` with four `VENDOR_EXT_KEY(...)` entries.
- Reported keys are emitted only when the shared helper decides the requested CPU set supports them.

## Dependencies
- Depends on `sifive.c` for descriptor storage.
- Uses generic hwprobe structures and SiFive vendor UAPI definitions.

## Integration Points
- Connects kernel vendor-extension discovery with the user-space hwprobe ABI for SiFive-specific features.

## Risks
- Report keys and descriptor bit positions must stay aligned across kernel internals and UAPI constants.
- Formatting and control are macro-driven, so shared helper regressions fan out here.

## Test/Build Signals
- Built when `CONFIG_RISCV_ISA_VENDOR_EXT_SIFIVE` is set.
- Runtime hwprobe enumeration is the main validation path; no direct tests are embedded here.
