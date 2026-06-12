# Research: sources/gcc/libsanitizer/hwasan/hwasan_registers.h

## Purpose
This header describes how HWASan captures register state for direct mismatch reporting on platforms that support inline register snapshots, currently AArch64.

## Important APIs/Data Structures
The main structure is `Registers`, containing `uptr x[32]`. The key helper is `GetRegisters()`, and the build-time capability macro is `CAN_GET_REGISTERS`.

## Control Flow
On AArch64, `GetRegisters()` uses inline assembly to store general-purpose registers into the array and then fills slot 30 with the return address and slot 31 with the frame pointer. On other architectures the header simply sets `CAN_GET_REGISTERS` to `0` and provides no capture helper.

## Dependencies
It depends on `sanitizer_common/sanitizer_common.h` and `sanitizer_platform.h`.

## Integration Points
`hwasan_checks.h` uses `GetRegisters()` on Fuchsia when it cannot rely on signal-mediated mismatch handling. The layout of `Registers` therefore feeds directly into report generation.

## Risks
This is architecture-specific inline assembly and therefore fragile. Register ordering and the special handling of slots 30 and 31 must stay aligned with whichever reporting code consumes the buffer.

## Test/Build Signals
The `CAN_GET_REGISTERS` macro is the main signal. Successful AArch64 compilation and correct register-rich reports on Fuchsia are the practical validation path.
