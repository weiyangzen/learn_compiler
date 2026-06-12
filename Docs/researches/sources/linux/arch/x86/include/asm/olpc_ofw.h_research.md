# Research: sources/linux/arch/x86/include/asm/olpc_ofw.h

## Purpose
Declares the x86 OLPC Open Firmware bridge used to detect the firmware, invoke OFW calls, map its page table entry, and build a device tree.

## Important APIs/Data Structures
- `OLPC_OFW_PDE_NR` and `OLPC_OFW_SIG` define the expected firmware mapping slot and signature.
- `olpc_ofw_is_installed()`, `olpc_ofw(name, args, res)`, and `__olpc_ofw()` expose the firmware-call interface.
- `olpc_ofw_detect()`, `setup_olpc_ofw_pgd()`, `olpc_ofw_present()`, and `olpc_dt_build_devicetree()` cover detection, permanent mapping, and device-tree construction.

## Control Flow
- The `olpc_ofw()` macro derives argument/result counts automatically from array sizes and forwards to the low-level entry point.
- When `CONFIG_OLPC` is disabled, the detection/setup helpers become no-ops.

## Dependencies
- The public interface is self-contained; callers are expected to supply arrays compatible with the firmware ABI.

## Integration Points
- Used during OLPC boot to decide whether Open Firmware is present in the expected memory location, then to issue firmware calls and synthesize a device tree.

## Risks
- Firmware interaction is brittle: the comments explicitly note that detection checks whether OFW lives in the proper memory range before use.
- The fixed PDE slot and signature are ABI-like assumptions that must stay aligned with OLPC firmware layout.

## Test/Build Signals
- The main build signal is `CONFIG_OLPC`.
- Runtime validation comes from successful firmware detection and subsequent device-tree construction on OLPC systems.
