# Research: sources/linux/arch/arm64/kvm/hyp_trace.h

## Purpose
This header exposes the optional initialization entrypoint for hypervisor tracing and provides a stub when tracing support is not configured.

## Important APIs/Data Structures
- `int kvm_hyp_trace_init(void);`
- Stub form: `static inline int kvm_hyp_trace_init(void) { return 0; }`

## Control Flow
- With `CONFIG_NVHE_EL2_TRACING`, callers link against the real implementation in `hyp_trace.c`.
- Without that config, callers compile against the inline no-op stub and can keep unconditional init calls.

## Dependencies
- Controlled entirely by the `CONFIG_NVHE_EL2_TRACING` build flag.

## Integration Points
- Allows generic KVM init code to call `kvm_hyp_trace_init()` without scattering ifdefs.
- Pairs directly with `hyp_trace.c`.

## Risks
- The stub returns success, so callers must treat tracing as optional infrastructure rather than a mandatory facility.

## Test/Build Signals
- This header is itself a build-surface adapter: the main signal is whether configuration selects the real symbol or the inline stub.
