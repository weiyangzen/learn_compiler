# Research: sources/linux/include/dt-bindings/firmware/qcom,scm.h

## Purpose
Defines Qualcomm SCM VMID constants used by firmware and memory-protection bindings. The IDs name secure, HLOS, modem, DSP, camera, display, WLAN, trusted VM, and OEM VM owners.

## Important APIs/Data Structures
Exports `QCOM_SCM_VMID_*` constants such as `TZ`, `HLOS`, `SSC_Q6`, `ADSP_Q6`, `CP_CAMERA`, `MSS_MSA`, `LPASS`, `WLAN`, `CDSP`, `TVM`, and `OEMVM`.

## Control Flow
No executable flow. DTS or SCM consumers use these constants as VMID arguments; Qualcomm SCM calls or memory assignment logic pass the numeric owner IDs to secure firmware.

## Dependencies
No includes. It depends on Qualcomm secure firmware using the same VMID assignments.

## Integration Points
Used in bindings that describe memory ownership or secure monitor interactions. It integrates Linux DT descriptions with SCM-mediated access-control operations.

## Risks
Wrong VMID values can create serious security or availability issues by assigning memory to the wrong execution environment. Numeric IDs are firmware ABI and should not be renumbered.

## Test/Build Signals
Build signals are preprocessing success. Runtime signals include successful SCM memory assignment calls and secure firmware errors when a VMID is invalid or unauthorized.
