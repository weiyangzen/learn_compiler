# Research: sources/linux/arch/arm64/kvm/trng.c

## Purpose
This file implements KVM’s arm64 SMCCC TRNG hypercall emulation. It answers guest firmware/OS requests for the TRNG version, feature discovery, UUID, and bounded random-number payloads.

## Important APIs/data structures
- `kvm_trng_call(struct kvm_vcpu *vcpu)`: main dispatch entry for TRNG SMCCC function IDs.
- `kvm_trng_do_rnd(struct kvm_vcpu *vcpu, int size)`: helper that validates the requested bit count, fills up to 192 bits of entropy, and returns them in SMCCC registers.
- Constants:
  `ARM_SMCCC_TRNG_VERSION_1_0`,
  local return codes `TRNG_SUCCESS`, `TRNG_NOT_SUPPORTED`, `TRNG_INVALID_PARAMETER`, `TRNG_NO_ENTROPY`,
  and `TRNG_MAX_BITS64`.
- Uses a fixed UUID `arm_smc_trng_uuid` for `ARM_SMCCC_TRNG_GET_UUID`.

## Control flow
- `kvm_trng_call()` reads the SMCCC function ID with `smccc_get_function(vcpu)` and switches over supported TRNG calls.
- Version/features paths return capability values directly.
- UUID path writes four 32-bit words into the SMCCC return registers and exits.
- `RND32`/`RND64` paths fall into `kvm_trng_do_rnd()`, which:
  reads requested bit count from `arg1`,
  rejects oversize requests,
  fills a bitmap from `get_random_long()`,
  clears unused high bits,
  packs return values in the SMCCC ABI format,
  then wipes the temporary buffer with `memzero_explicit()`.

## Dependencies
- `linux/arm-smccc.h` for SMCCC function identifiers and calling conventions.
- `linux/kvm_host.h` and `asm/kvm_emulate.h` for vCPU accessors and return-value helpers.
- `kvm/arm_hypercalls.h` for arm64 KVM hypercall integration.
- Kernel randomness via `get_random_long()`.

## Integration points
- Invoked from the arm64 KVM hypercall handling path when a guest issues a TRNG SMCCC call.
- Returns data solely through SMCCC guest register conventions; it does not allocate persistent per-vCPU state.

## Risks
- Entropy requests larger than the supported packing size are rejected, so callers must obey the ABI’s size contract.
- The code advertises support rather than propagating a host “no entropy” condition; there is a defined `TRNG_NO_ENTROPY` constant but the current implementation always sources from the kernel RNG and never returns it.
- ABI packing differs between `RND32` and `RND64`; regressions here would be guest-visible immediately.

## Test/build signals
- Build signal: small, self-contained translation unit with dependencies on SMCCC and KVM hypercall headers.
- Runtime signal: guest firmware/OS invoking `ARM_SMCCC_TRNG_*` should see consistent version, UUID, and bounded random values.
- Security signal: `memzero_explicit()` shows explicit intent to avoid leaving entropy material in the stack buffer after servicing a call.
