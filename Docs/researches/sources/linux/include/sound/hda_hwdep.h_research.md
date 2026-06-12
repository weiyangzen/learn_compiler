# Research: sources/linux/include/sound/hda_hwdep.h

## Purpose
This header defines the userspace hwdep ioctl ABI for raw HDA codec verb access and widget-capability queries. It is a small UAPI-adjacent contract used by diagnostic tools and low-level HDA utilities.

## Important APIs/Data Structures
`HDA_HWDEP_VERSION` identifies ABI version 1.0.0. `HDA_VERB(nid, verb, param)` composes the 32-bit command payload using `HDA_REG_NID_SHIFT`, `HDA_REG_VERB_SHIFT`, and `HDA_REG_VAL_SHIFT`. `struct hda_verb_ioctl` carries a command in `verb` and returns the codec response in `res`. Ioctls are `HDA_IOCTL_PVERSION`, `HDA_IOCTL_VERB_WRITE`, and `HDA_IOCTL_GET_WCAP`.

## Control Flow
Userspace opens the HDA hwdep device, asks for protocol version if needed, then issues verb write/read requests or widget capability queries. Kernel hwdep handlers decode the command, execute it against the selected codec, and place the result in the same ioctl structure.

## Dependencies
This header does not include other local headers. It depends on Linux ioctl encoding macros and fixed-width integer types being available in the includer context.

## Integration Points
The interface is consumed by HDA hwdep implementations and userspace ALSA diagnostic tooling. It complements `hda_codec.h` and `hda_verbs.h` by exposing selected low-level verb access outside the kernel.

## Risks
Raw verb access can perturb codec state and bypass higher-level cache or power sequencing. ABI layout must remain stable because userspace depends on ioctl numbers and `struct hda_verb_ioctl`. Incorrect command composition can target the wrong node or verb.

## Test/Build Signals
Build signals are successful compilation of HDA hwdep support. Runtime signals include `HDA_IOCTL_PVERSION` returning the expected version, raw verb commands producing sane responses, and widget capability queries matching codec parser observations.
