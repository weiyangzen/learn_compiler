# Research: sources/llvm-project/lldb/examples/python/diagnose_nsstring.py

## Purpose
This file implements the LLDB command `diagnose-nsstring`, a diagnostic helper for understanding why LLDB's NSString summary formatter chooses a particular decoding path or fails. It evaluates an NSString expression, inspects CoreFoundation string layout bits, computes expected data locations, and dumps nearby memory.

## Important APIs/Data Structures
`diagnose_nsstring_Command_Impl` is the command implementation. It uses `SBExpressionOptions`, `SBTarget.EvaluateExpression`, `SBFrame.EvaluateExpression`, `SBValue` child accessors, and `SBProcess` memory reads. The embedded C expression defines `$__lldb__CFString` and `$__lldb__notInlineMutable` structures matching expected CFString storage variants.

`read_memory(process, location, size)` reads bytes one at a time with `ReadUnsignedFromMemory` and formats each as hex plus a character hint.

## Control Flow
The command validates target/process, evaluates the user's expression dynamically, prints the resulting value, extracts the object address, then evaluates a typed dereference of that address as the synthetic CFString structure. It derives flags from `_cfinfo`, including mutable, inline, explicit-length, unicode, special `NSPathStore2`, and null-terminated state.

Based on those flags and target pointer size/endianness, it computes the explicit length offset and the expected string data pointer or inline data location. It prints the inferred layout state, explicit length when available, and memory dumps around the string contents and object address.

## Dependencies
The script depends on LLDB's Python API and the target process being readable. Its structural assumptions are tied to Apple CoreFoundation/NSString private layout conventions and pointer-size-specific bitfields.

## Integration Points
`__lldb_init_module` registers `diagnose-nsstring` using `command script add`. It is meant to run in an active LLDB session with a valid target, process, and preferably a selected frame. The command complements LLDB data formatter development by showing the formatter's low-level inputs.

## Risks
Private NSString/CFString layouts can change across OS releases, architectures, or bridged implementations. The helper may run target code through dynamic expression evaluation. `read_memory` has Python 3 oddities, including comparing an integer byte to `"\n"` and confusing conditional string concatenation on read errors. It reads up to 5 KiB around the object without much guarding beyond LLDB memory errors, so output can be noisy.

## Test/Build Signals
There are no automated tests. Validation requires an Apple platform debug session with NSString objects, importing the module, and running examples such as `diagnose-nsstring @"Hello world"`. Signals include successful expression evaluation, sensible `_cfinfo` flags, and memory dumps at plausible addresses.
