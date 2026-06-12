# Research: sources/linux/drivers/input/mouse/synaptics.h

## Purpose

This header defines the Synaptics PS/2 protocol constants, capability bit decoders, packet/runtime data structures, and public init/detect/reset prototypes shared between the Synaptics driver and the psmouse core.

## Important APIs/Data Structures

- Query command constants such as `SYN_QUE_IDENTIFY`, `SYN_QUE_MODEL`, `SYN_QUE_CAPABILITIES`, `SYN_QUE_RESOLUTION`, and extended capability queries define the device-information reads used by `synaptics.c`.
- Mode bits such as `SYN_BIT_ABSOLUTE_MODE`, `SYN_BIT_HIGH_RATE`, `SYN_BIT_DISABLE_GESTURE`, and `SYN_BIT_W_MODE` describe the hardware mode byte programmed over PS/2.
- Bit-extraction macros decode model, capability, extended capability, mode, and identity fields, including clickpad, image sensor, InterTouch, SecurePad, and external-button support.
- `enum synaptics_pkt_type` names the packet validation modes for old absolute, new absolute, strict, and relaxed packet parsing.
- `struct synaptics_hw_state`, `struct synaptics_device_info`, and `struct synaptics_data` define decoded packet state, static queried hardware data, and per-device driver state.

## Control Flow

- This file has no executable control flow, but it controls runtime behavior by determining how raw 24-bit query responses and 6-byte packet fields are interpreted.
- The init path fills `struct synaptics_device_info`; packet handling populates `struct synaptics_hw_state`; `struct synaptics_data` links both to psmouse callbacks and pass-through state.
- Conditional behavior in the C file is driven directly by macros such as `SYN_MODEL_NEWABS()`, `SYN_CAP_PASS_THROUGH()`, `SYN_CAP_MULTIFINGER()`, `SYN_CAP_INTERTOUCH()`, and `SYN_ID_DISGEST_SUPPORTED()`.

## Dependencies

- Assumes kernel bit helpers such as `BIT()` and `GENMASK()` are visible through included kernel headers in consumers.
- The prototypes require `struct psmouse`, so consumers must include this after or alongside psmouse declarations.
- The data structures are tightly coupled to `synaptics.c` packet parsing and the psmouse protocol selection layer.

## Integration Points

- Used by `synaptics.c` as its private protocol contract and by psmouse code that calls Synaptics detection or initialization.
- `synaptics_init_smbus()` is the bridge declaration used when Synaptics PS/2 probing can instantiate an RMI4 SMBus companion.
- The macros encode userspace-visible behavior indirectly by affecting input capabilities, axis ranges, button mappings, and MT reporting.

## Risks

- Misinterpreting a capability bit can enable unsupported packet paths, expose wrong input capabilities, or skip required fallbacks.
- The extended capability comments document firmware quirks and ambiguous fields; treating those fields as universal can regress older devices.
- `struct synaptics_data` is stored as `psmouse->private`, so layout changes must stay synchronized with all users in `synaptics.c`.

## Test/Build Signals

- Build signal: all prototypes and macro references must compile for both `CONFIG_MOUSE_PS2_SYNAPTICS` and SMBus-enabled variants.
- Runtime signal: decoded identity/capability fields produce correct model logs and input capabilities.
- Regression signal: wrong packet type, clickpad, InterTouch, or external-button decisions usually appear as missing buttons, bad axes, or failed initialization in `synaptics.c`.
