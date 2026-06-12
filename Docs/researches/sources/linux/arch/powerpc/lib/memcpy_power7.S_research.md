# Research: sources/linux/arch/powerpc/lib/memcpy_power7.S

## Purpose
This file contains the Power7-tuned `memcpy` implementation used as the runtime alternate for large or feature-rich PPC64 systems.

## Important APIs/Data Structures
The main API is `memcpy_power7`. Important internal pieces are the non-VMX bulk copy loop, the optional VMX path for large copies, `enter_vmx_ops` / `exit_vmx_ops`, and vector permute logic for unaligned VMX copies.

## Control Flow
The function saves the destination pointer, rejects very short lengths to a tail path, and on Altivec-capable systems can jump into a VMX path for copies larger than 4 KiB. The scalar path aligns the source, copies 128-byte cacheline chunks, then handles 64/32/16-byte and sub-16-byte tails. The VMX path enables vector state, configures stream prefetch, distinguishes relatively aligned versus unaligned source/destination pairs, aligns the destination to 16 and then 128 bytes, and uses vector loads/stores or permutes to move data efficiently before restoring VMX state and returning the original destination.

## Dependencies
It depends on Altivec availability, PowerPC stream prefetch macros, and the surrounding architecture VMX state-management helpers.

## Integration Points
`memcpy_64.S` can branch here through feature-fixup patching. This makes the file a drop-in fast path behind the standard `memcpy` symbol rather than a separate public API.

## Risks
The implementation is tuned for throughput and assumes non-overlapping buffers. VMX-state transitions, prefetch setup, and unaligned permute logic all widen the failure surface if the dispatch conditions are wrong.

## Test/Build Signals
The makefile adds this object for `CONFIG_PPC_BOOK3S_64`. The file includes `SELFTEST_CASE` hooks and is clearly intended to be exercised through the normal `memcpy` entry after runtime patching.
