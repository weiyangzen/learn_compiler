# Research: sources/linux/arch/powerpc/include/asm/kvm_fpu.h

## Purpose
Declares the software floating-point helper entry points used by KVM instruction emulation on PowerPC. The header covers both single-precision (`fps_*`) and double-precision (`fpd_*`) arithmetic/compare/convert helpers.

## Important APIs/Data Structures
Important APIs are the single-precision helpers like `fps_fres`, `fps_fadds`, `fps_fdivs`, `fps_fsel`; the double-precision compare helpers `fpd_fcmpu` and `fpd_fcmpo`; the macro-generated `fpd_*` arithmetic declarations; and the conversion helpers `kvm_cvt_fd()` and `kvm_cvt_df()`.

## Control Flow
There is no control flow in the header beyond macro expansion. The intended runtime path is that instruction emulation decodes an FP or VSX operation and then calls the matching helper with explicit FPSCR, CR, destination, and source pointers.

## Dependencies
Dependencies are light: only fixed-width integer types. The actual implementation is elsewhere, but callers need the surrounding KVM emulation layer to provide correctly packed operand buffers and status-register storage.

## Integration Points
This header integrates with KVM load/store and arithmetic instruction emulation, especially when the guest operation must be emulated in software rather than executed natively. It also helps isolate FP semantics from the general decode logic.

## Risks
Risk comes from ABI and operand-format expectations. Since helpers operate on raw `u32`/`u64` buffers and side-effect FPSCR/CR pointers, mismatched calling conventions or endian assumptions can silently corrupt guest-visible FP state.

## Test/Build Signals
Build signals are ordinary linker and compile coverage across KVM emulation sources that call these helpers. Runtime signals should include FP instruction emulation tests, compare-result verification, and conversion-path coverage between single and double precision.
