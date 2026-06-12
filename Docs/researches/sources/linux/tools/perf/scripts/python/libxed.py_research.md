# Research: sources/linux/tools/perf/scripts/python/libxed.py

## Purpose
This file provides a small Python `ctypes` wrapper around Intel XED for perf scripts that need instruction disassembly, especially `intel-pt-events.py`.

## Important APIs and Data Structures
`xed_state_t` mirrors the XED state fields needed for machine mode and width. `XEDInstruction` owns a padded decoded-instruction buffer, state object, and formatting buffer. `LibXED` loads `libxed.so`, binds function signatures, initializes XED tables, creates instruction wrappers, sets decode mode, and disassembles one instruction.

## Control Flow
`LibXED.__init__` first tries the dynamic loader path, then `/usr/local/lib/libxed.so`, configures exported XED functions, and initializes tables. Callers allocate an `Instruction`, call `SetMode`, then call `DisassembleOne`. The latter keeps mode, decodes bytes, formats AT&T syntax, decodes text for Python 3, and returns an instruction length plus text.

## Dependencies
The wrapper depends on a separately installed Intel XED shared library and Python `ctypes`. It assumes XED ABI symbols such as `xed_decode`, `xed_format_context`, and `xed_decoded_inst_zero_keep_mode`.

## Integration Points
`intel-pt-events.py` imports `LibXED` and uses `Instruction`, `SetMode`, and `DisassembleOne` when printing instruction traces. The wrapper is intentionally local and does not integrate with perf's C disassembler APIs.

## Risks
The decoded instruction structure is represented as an oversized byte array and the instruction length is read from byte offset 166, which is ABI-fragile. Library load failures surface as exceptions to callers. Mode values are numeric constants rather than symbolic XED definitions.

## Test and Build Signals
No direct test exists here. A functional signal is successful import and disassembly during `perf script -s intel-pt-events.py --insn-trace` on a system with `libxed.so` installed.
