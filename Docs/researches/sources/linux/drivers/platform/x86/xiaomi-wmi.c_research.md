# Research: sources/linux/drivers/platform/x86/xiaomi-wmi.c

## Purpose
`xiaomi-wmi.c` maps selected Xiaomi laptop WMI event GUIDs to Linux input key events. It exposes special firmware keys through an input device instead of requiring userspace to parse WMI notifications directly.

## Important APIs/Data Structures
`struct xiaomi_wmi` stores the input device, a mutex protecting key press/release emission, and the key code associated with the matched WMI GUID. `xiaomi_wmi_id_table` maps GUIDs to key codes with `XIAOMI_DEVICE()`, currently enabling the Fn key as `KEY_PROG1` and Fn-F7 as `KEY_CUT`.

## Control Flow
The WMI core matches a GUID and calls `xiaomi_wmi_probe()`, which validates the context key code, allocates state and an input device, sets EV_KEY and the single key bit, and registers the input device. Each WMI notification calls `xiaomi_wmi_notify()`, which serializes a key press sync followed by key release sync.

## Dependencies
The driver depends on the WMI bus, devm allocation, input subsystem APIs, mutexes, and Linux input-event key codes.

## Integration Points
It registers as a `wmi_driver` with `.no_singleton = true`, allowing separate instances for multiple GUIDs. Userspace receives events through the standard input layer. The commented GUID entries document known but intentionally disabled mappings.

## Risks
Each WMI instance reports exactly one key code; wrong GUID-to-key mapping changes user-visible keyboard behavior. The driver emits synthetic press and release for every notification and does not inspect payload data, so GUIDs with richer event semantics would be mishandled. Disabled GUIDs may indicate unresolved duplicate or firmware-specific behavior.

## Test/Build Signals
Build coverage requires WMI and input support. Runtime validation should check that matching Xiaomi firmware registers one input device per enabled GUID, WMI events emit press/release pairs, no events interleave across the mutex, and disabled GUIDs do not produce unexpected keys.
