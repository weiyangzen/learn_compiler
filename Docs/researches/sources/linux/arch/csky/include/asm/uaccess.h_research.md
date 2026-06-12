# Research: sources/linux/arch/csky/include/asm/uaccess.h

## Purpose
This header defines architecture-local constants, inline helpers, declarations, and ABI contracts needed by other files in the assigned subtree. Its main surface area is exposed through __ASM_CSKY_UACCESS_H, __put_user_asm_b, __put_user_asm_h, __put_user_asm_w, __put_user_asm_64, __put_user_fn. The header comment states: SPDX-License-Identifier: GPL-2.0.

## Important APIs/Data Structures
Key named items: __put_user_fn, __get_user_fn. Notable macros/constants: __ASM_CSKY_UACCESS_H, __put_user_asm_b, __put_user_asm_h, __put_user_asm_w, __put_user_asm_64, __put_user_fn, __get_user_asm_common, __get_user_asm_64. External interfaces referenced or declared: __put_user_bad, __get_user_bad. Direct header dependencies start with: asm-generic/uaccess.h.

## Control Flow
Control flow is compile-time only: preprocessor guards, conditional macros, and inline helpers shape how including translation units behave at compile time or during very small call sites.

## Dependencies
The file directly includes asm-generic/uaccess.h, tying it to architecture register definitions, generic kernel helpers, or generated headers. It also relies on externally provided symbols such as __put_user_bad, __get_user_bad. Header consumers inherit its assumptions transitively, so any macro layout or constant mismatch can propagate widely through the architecture build.

## Integration Points
The header sits in the middle of the architecture include graph and is meant to be pulled indirectly by kernel core code as well as directly by arch-specific .c/.S files.

## Risks
Because headers are widely reused, a wrong constant or inline semantic change would fan out into many callers at compile time. Fault-recovery paths are explicitly involved, so exception-table or fixup mismatches can turn recoverable probes into fatal traps. User-memory or privilege-boundary handling is visible here, which raises the risk of security-sensitive access-control regressions.

## Test/Build Signals
Headers are validated indirectly when including translation units compile cleanly across the relevant ABI and CPU configurations.
