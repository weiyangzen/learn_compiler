# Research: sources/linux/include/math-emu/soft-fp.h

## Purpose
This is the umbrella header for the software floating-point emulator. It defines shared rounding, exception, class, work-bit, and machine-integration macros, includes the limb operation headers, and exposes integer typedefs needed by the soft-fp implementation.

## Important APIs/Data Structures
- `_FP_WORKBITS`, `_FP_WORK_LSB`, `_FP_WORK_ROUND`, `_FP_WORK_GUARD`, and `_FP_WORK_STICKY` reserve low-order guard bits for rounding.
- `FP_RND_NEAREST`, `FP_RND_ZERO`, `FP_RND_PINF`, `FP_RND_MINF`, and `FP_ROUNDMODE` define rounding policy.
- `FP_EX_*`, `FP_SET_EXCEPTION`, `FP_UNSET_EXCEPTION`, `FP_CUR_EXCEPTIONS`, and `FP_CLEAR_EXCEPTIONS` define exception accumulation.
- `FP_DECL_EX`, `FP_INIT_ROUNDMODE`, `FP_HANDLE_EXCEPTIONS`, `FP_DENORM_ZERO`, `FP_INHIBIT_RESULTS`, and `FP_TRAPPING_EXCEPTIONS` are customization points for the architecture machine header.
- `FP_CLS_NORMAL`, `FP_CLS_ZERO`, `FP_CLS_INF`, and `FP_CLS_NAN` define the internal value classes.

## Control Flow
A soft-fp routine includes this header, declares exception state with `FP_DECL_EX`, initializes rounding, unpacks operands through a precision header, runs generic operation macros, packs the result, and finally handles exceptions. The `_FP_ROUND` macro inspects work bits, records inexact status, and dispatches to the configured rounding mode.

## Dependencies
The first dependency is `asm/sfp-machine.h`, which defines word types and can override machine behavior. If byte order is not provided there, `<endian.h>` is included. The header includes `op-1.h`, `op-2.h`, `op-4.h`, `op-8.h`, and `op-common.h`, and it pulls in `<stdlib/longlong.h>` when `umul_ppmm` is not already defined.

## Integration Points
Architecture code integrates by providing `sfp-machine.h` definitions for word type, exception bits, NaN policy, and low-level arithmetic. Precision headers such as `single.h` and `quad.h` sit above this file, while arithmetic helpers under `op-*` sit below it. Compiler helper implementations include this file as their common runtime macro environment.

## Risks
Defaults deliberately make many exception constants zero, which is useful for minimal ports but risky if callers expect IEEE status flags. `FP_EX_UNDERFLOW` has an empty default definition in this file, so machine headers must be checked carefully. Because the implementation uses macros and generated symbol names, errors are mostly compile-time or silent semantic problems rather than ordinary type errors.

## Test/Build Signals
Build signals include successful inclusion with the architecture `sfp-machine.h` and availability of `longlong.h` helpers. Behavioral tests should check rounding modes, inexact detection, exception accumulation/clearing, denormal-zero policy, result inhibition, and integration with each precision header used by the architecture.
