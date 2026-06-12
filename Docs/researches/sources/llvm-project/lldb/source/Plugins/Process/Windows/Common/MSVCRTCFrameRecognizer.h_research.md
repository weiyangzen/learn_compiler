# Research: sources/llvm-project/lldb/source/Plugins/Process/Windows/Common/MSVCRTCFrameRecognizer.h

## Purpose
`MSVCRTCFrameRecognizer.h` declares the Windows-specific frame recognizer that identifies MSVC CRT run-time check failure stops.

## Important APIs/data structures
- `RegisterMSVCRTCFrameRecognizer(ProcessWindows &process)` installs the recognizer on a target.
- `MSVCRTCRecognizedFrame` derives from `RecognizedStackFrame` and stores the stop description in `m_stop_desc`.
- `MSVCRTCFrameRecognizer` derives from `StackFrameRecognizer`, names itself, and overrides `RecognizeFrame`.

## Control flow
The declarations support a registration-then-recognition flow: process setup registers the recognizer, and LLDB calls `RecognizeFrame` when stack frames are examined.

## Dependencies
The header includes `ProcessWindows.h` and `lldb/Target/StackFrameRecognizer.h`, tying the recognizer directly to the Windows process implementation and LLDB's stack-frame recognition framework.

## Integration points
The recognizer adds user-facing stop descriptions without altering core exception dispatch. It is specific to `ProcessWindows` because it queries the active Windows exception code.

## Risks
Including `ProcessWindows.h` in the header increases coupling. The recognized-frame class relies on protected or inherited stop-description storage from `RecognizedStackFrame`, so upstream API changes could require updates.

## Test/build signals
Build coverage confirms `RecognizedStackFrame` and `StackFrameRecognizer` APIs remain compatible. Runtime signal is a stop reason description that includes the MSVC run-time check message.
