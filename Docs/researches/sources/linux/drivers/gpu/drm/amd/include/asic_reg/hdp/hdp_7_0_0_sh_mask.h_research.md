# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_7_0_0_sh_mask.h

## Purpose
This generated AMDGPU register header defines HDP 7.0.0 bit shifts and masks for the `hdp_hdpdec` register block. It is the field-level contract for code that programs or decodes HDP 7.0.0 MMHUB, host path, MEMIO, XDP, peer-to-peer, and IOV violation registers.

## Important APIs/Data Structures
- `HDP_MMHUB_TLVL__*` and `HDP_MMHUB_UNITID__*` define HDP/XDP/XDP-mailbox traffic-level and unit-id fields.
- Non-surface base, info, and high-base fields encode aperture address bits, swap mode, and VMID, while surface and non-surface flag fields expose read/write flag state and clear operations.
- `HDP_HOST_PATH_CNTL__*`, `HDP_MISC_CNTL__*`, `HDP_MEM_POWER_CTRL__*`, and `HDP_CLK_CNTL__*` define host write-combine behavior, stall timers, early write acknowledgment protection, simultaneous access policy, NACK/FED controls, memory power timing, and clock overrides.
- `HDP_MMHUB_CNTL__*` includes request attributes plus HDP 7.0.0 override bits for RO, GCC, and snoop behavior.
- `HDP_MEMIO_*` fields define the indirect memory-I/O control, address, status/error, and data registers.
- `HDP_XDP_BUSY_STS__*`, `HDP_XDP_MMHUB_ERROR__*`, and `HDP_XDP_MMHUB_ERROR_CLR__*` describe busy and MMHUB error status plus explicit clear fields in the low status area.
- XDP direct-to-HDP, P2P BAR, mailbox, HDP memory-client, host, IPH, flush-status, sticky, check, BAR high-address, and framebuffer-base fields describe the XDP programming window.
- `HDP_XDP_GPU_IOV_VIOLATION_LOG__*` and `HDP_XDP_GPU_IOV_VIOLATION_LOG2__*` expose virtualization violation status, multiple-violation state, address fragment, opcode, VF flag, VFID, and initiator ID.

## Control Flow
Consuming code performs mask-and-shift operations with these macros while accessing offsets from `hdp_7_0_0_offset.h`. Common flows include initializing MMHUB traffic attributes, configuring the non-surface and host path, issuing MEMIO transactions, programming XDP P2P and mailbox windows, requesting direct-to-HDP flushes, polling busy or flush status, and logging or clearing MMHUB and GPU IOV violation conditions.

## Dependencies
The header has no C includes and uses `_hdp_7_0_0_SH_MASK_HEADER` as its include guard. It depends on HDP 7.0.0 register semantics and should be paired with `hdp_7_0_0_offset.h`. It also assumes the wider AMDGPU register helper pattern where masks and shifts are applied to 32-bit MMIO values.

## Integration Points
- HDP 7.0.0 ASIC setup for MMHUB traffic levels, unit IDs, request attributes, host path, and clocks.
- Memory aperture, VMID, swap, and BAR programming paths.
- MEMIO helper code for indirect memory transactions and VF/VFID-scoped access.
- XDP flush, P2P, mailbox, host-configuration, and peer-read enablement paths.
- Reset, fault, and debug code that decodes busy, sticky, MMHUB error, error-clear, and GPU IOV violation logs.

## Risks
- HDP 7.0.0 adds or changes fields relative to HDP 6.0.0, especially MMHUB overrides, error-clear support, and GPU IOV violation VFID width; cross-version macro reuse is unsafe.
- Clear fields require careful write semantics; a broad mask write could clear more error state than intended.
- VF/VFID and IOV violation fields are security and isolation relevant, so decoding errors can misattribute a fault or target the wrong virtual function.
- Reserved fields and reserved direct-to-HDP slots should be preserved or ignored according to hardware rules, not blindly written.
- These macros encode field layout only; they do not enforce value width, ordering, polling timeouts, or read-modify-write safety.

## Test/Build Signals
Build success for HDP 7.0.0 ASIC support confirms macro availability. Runtime signals include correct version and register-dump decoding, stable host-path access, successful MEMIO completion, clean XDP flush and P2P operation, correct MMHUB error capture and clearing, and accurate GPU IOV violation reporting during virtualization fault tests.
