# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/gic_private.h

## Purpose
This private header defines the internal operation contract shared by the ARM GIC wrapper and concrete GIC implementations. It is intentionally scoped to the KVM selftest GIC library, not public test code.

## Important APIs/data structures
`struct gic_common_ops` is a vtable of guest-side interrupt-controller operations: global init, per-CPU init, enable/disable, interrupt acknowledge and completion, split EOI mode, priority mask and priority setting, active and pending bit manipulation, edge/level configuration, and interrupt group control. The header also declares `extern const struct gic_common_ops gicv3_ops`.

## Control flow
There is no executable control flow in this header. Its layout determines how `gic.c` dispatches calls after selecting an implementation and how `gic_v3.c` exports the GICv3 implementation.

## Dependencies
The header assumes `u64`, `u32`, and `bool` are available from including translation units. It is included after broader KVM/GIC headers in the C files that use it.

## Integration points
`gic.c` consumes this vtable as an opaque implementation interface. `gic_v3.c` defines `gicv3_ops` with concrete callbacks. Adding another GIC implementation would require another `const struct gic_common_ops` and selection logic in `gic.c`.

## Risks
Because the structure is a private ABI between C files, adding, reordering, or changing fields requires all implementations to be updated together. Missing callbacks would cause compile-time initializer gaps or runtime NULL dispatch if not caught.

## Test/build signals
Successful build validates that `gicv3_ops` provides all required fields. Runtime coverage comes indirectly through ARM64 interrupt tests that call the public GIC helpers.
