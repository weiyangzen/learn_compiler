# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_common_interceptors_vfork_aarch64.inc.S

## Purpose
This assembly file provides the Linux AArch64 `vfork` interceptor wrapper. It preserves the return address outside the normal stack frame so sanitizer bookkeeping survives `vfork`'s double-return behavior.

## Important APIs/Data Structures
The wrapper uses `COMMON_INTERCEPTOR_SPILL_AREA` as off-stack storage, calls the intercepted target through `_ZN14__interception10real_vforkE`, and invokes `COMMON_INTERCEPTOR_HANDLE_VFORK` in the parent path. It also uses AArch64-specific `paciasp`/`autiasp` hints and emits `GNU_PROPERTY_BTI_PAC_GCS`.

## Control Flow
The wrapper signs and saves `x30`, stores it in the shared spill area, then calls the real `vfork` without creating a normal frame. After the call it saves the return value on the stack, skips the handler in the child (`x0 == 0`), and calls `COMMON_INTERCEPTOR_HANDLE_VFORK` only in the parent with the pre-call stack pointer. It then reloads `x30`, restores the return value, authenticates the pointer, and returns.

## Dependencies
It depends on Linux AArch64 assembly support from `sanitizer_asm.h` and `builtins/assembly.h`, plus the interception-layer symbol naming macros.

## Integration Points
This object is assembled into the sanitizer runtime and paired with a C/C++ `COMMON_INTERCEPTOR_HANDLE_VFORK` implementation. The trampoline and alias macros make the wrapper visible as the intercepted `vfork` symbol.

## Risks
This code is highly ABI-sensitive: register save/restore order, pointer-authentication handling, and parent/child branching must all match kernel and toolchain expectations. Any mistake risks crashing after `vfork` or returning through a corrupted control-flow path.

## Test/Build Signals
Compilation is limited to `__aarch64__` on Linux. The presence of the wrapper symbol, trampoline, and GNU property note are the main build-time indicators that the arch-specific path was assembled correctly.
