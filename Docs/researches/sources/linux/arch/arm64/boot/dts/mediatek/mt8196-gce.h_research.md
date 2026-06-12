# Research: sources/linux/arch/arm64/boot/dts/mediatek/mt8196-gce.h

## Purpose
This header defines the Global Command Engine (GCE) constants for the MT8196 SoC. It provides thread-priority values, hardware event IDs, and software synchronization tokens used by CMDQ/GCE clients in devicetree-adjacent and driver-facing code to coordinate command execution with hardware state transitions.

## Important APIs/Data Structures
The file is a flat constant catalog built from macros rather than structs or enums. Its important API families are:
- Thread priorities: `CMDQ_THR_PRIO_LOWEST` through `CMDQ_THR_PRIO_HIGHEST`.
- GCE0 event IDs, mostly display-oriented, including parameterized families such as `CMDQ_EVENT_DISP0_STREAM_SOF(n)`, `CMDQ_EVENT_DISP1_FRAME_DONE_SEL(n)`, `CMDQ_EVENT_MML0_STREAM_SOF(n)`, and overlay/mutex/reset events.
- GCE1 event IDs, described as mainly non-display hardware events.
- Software sync tokens for subsystem handshakes, power control, secure-world coordination, user tokens, and timer-based polling, such as `CMDQ_SYNC_SECURE_THR_EOF` and `CMDQ_TOKEN_GPR_TIMER_R(n)`.

The key data representation is a stable integer namespace. Parameterized macros encode contiguous ID ranges with simple addition, while singleton macros document fixed event numbers.

## Control Flow
The header itself has no executable control flow, but it defines the identifiers that drive CMDQ control flow at runtime:
1. A CMDQ client selects a GCE thread priority.
2. The client emits wait/clear/set instructions referencing these event IDs or software tokens.
3. Hardware signals or peer software actions satisfy those waits.
4. The GCE scheduler arbitrates execution according to the documented priority model, where higher-priority threads preempt lower-priority work and equal-priority work is round-robin scheduled.

The internal organization of the file mirrors that runtime use:
- Priority definitions first.
- GCE0 display-centric event namespaces next.
- GCE1 non-display event namespaces after that.
- Software token namespaces at the end, including common tokens shared with secure or user-space-facing coordination schemes.

## Dependencies
This header has no explicit `#include`, so its dependencies are semantic rather than textual:
- CMDQ/GCE driver code must interpret these numeric IDs consistently.
- Client drivers must use the same event numbering contract when issuing wait/clear operations.
- Secure-world integrations depend on specific token stability, explicitly called out for `CMDQ_SYNC_SECURE_THR_EOF`.

Because the file is pure macro data, the real dependency is on preserving numeric ABI compatibility across firmware, kernel driver, and client code.

## Integration Points
This header integrates with:
- MediaTek CMDQ/GCE drivers.
- Display, MML, overlay, DSI, DP, DPTX/eDPTX, and video/codec client drivers that wait on hardware events.
- Power-management and security handshakes that use software tokens.

The comments identify two major integration domains:
- `GCE0` is primarily for display hardware and related multimedia pipelines.
- `GCE1` is primarily for non-display hardware.

The software-token section also shows integration with secure world, APUSYS, image system QoS/power orchestration, and generic user/token-based synchronization.

## Risks
- Numeric stability is critical. Any accidental renumbering would break clients silently because the interface is plain integers.
- Sparse numbering and multiple parameterized ranges make off-by-one mistakes easy during maintenance.
- There are intentional-looking numeric aliases in the common token block, such as `CMDQ_SYNC_TOKEN_USER_1` and `CMDQ_SYNC_TOKEN_TPR_LOCK` both using `942`, and `CMDQ_SYNC_TOKEN_POLL_MONITOR` and `CMDQ_SYNC_TOKEN_TZMP_DISP_WAIT` both using `943`. If those aliases are not intentional, they would cause synchronization collisions.
- The file spans multiple hardware domains, so local edits for one subsystem can accidentally overlap another subsystem’s ID space.
- Comments are part of the contract here; if they drift from the numeric definitions, client developers may misuse ranges even when the preprocessor output is valid.

## Test/Build Signals
Build-time validation is limited to header parsing and successful compilation of CMDQ-related code that references these macros. There is little static protection against wrong numbers because most consumers only need an integer constant.

Stronger signals come from runtime behavior:
- CMDQ waits should unblock on the expected display, MML, overlay, DSI, DP, or codec events.
- Secure-path tasks should complete when `CMDQ_SYNC_SECURE_THR_EOF` is used.
- Power-control flows for DIP/TRAW/image subsystems should not deadlock when using the defined software tokens.
- Timer-based sleep/poll paths should function correctly with `CMDQ_TOKEN_GPR_TIMER_R(n)`.
