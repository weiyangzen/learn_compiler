# Research: sources/linux/arch/powerpc/mm/maccess.c

## Purpose
Provides the architecture-specific policy check for kernel no-fault copying on PowerPC.

## Important APIs and Data Structures
- The only API is `copy_from_kernel_nofault_allowed(const void *unsafe_src, size_t size)`.
- It does not maintain local data structures; it delegates the decision to `is_kernel_addr()`.

## Control Flow
The function simply returns whether the source address is considered a kernel address. The `size` parameter is currently unused, so the policy is address-space based rather than range-based.

## Dependencies
Depends on generic no-fault copy infrastructure and PowerPC address classification helpers. The surrounding includes indicate ties to instruction decoding support, but this file itself does not inspect opcodes.

## Integration Points
Called by generic kernel no-fault access helpers to decide whether PowerPC should permit a no-fault read from a given source address. It feeds into exception-table-backed diagnostics and probing utilities.

## Risks
The implementation is intentionally minimal; if future callers need finer-grained checks than “is this a kernel address,” this function will be too permissive. Because `size` is ignored, range wrap or cross-boundary constraints are not enforced here.

## Test and Build Signals
There are no exports or init hooks; the signal is linkage from generic no-fault access code. The tiny implementation suggests it is intended as a policy override rather than a complex subsystem.
