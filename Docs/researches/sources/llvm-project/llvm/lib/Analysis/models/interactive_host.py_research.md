# Research: sources/llvm-project/llvm/lib/Analysis/models/interactive_host.py

Source group: `group-006262-a59f8f66afc3`
Grouped report: `Docs/researches/groups/group-006262-a59f8f66afc3_research.md`

## `sources/llvm-project/llvm/lib/Analysis/models/interactive_host.py`
- Purpose: FIFO-based interactive host for testing LLVM’s `InteractiveModelRunner`; it launches the compiler, reads streamed observations, prints features, and sends advice back synchronously.
- Important symbols: `send()` serializes scalar advice according to a `log_reader.TensorSpec`; `run_interactive()` creates `<root>.in`/`<root>.out` FIFOs, spawns the compiler, uses `log_reader.read_header` and `read_one_observation`, and calls a user callback `make_response`.
- Dependencies: local `log_reader`, `ctypes` for binary layout, `subprocess.Popen`, named pipes via `os.mkfifo`, and the compiler-side protocol matching the same rootname.
- Integration role: reusable test harness for pass-specific interactive ML tests, bridging textual event headers and binary tensor payloads.
- Risks: `send()` currently asserts `int64` advice only despite a `Union[int, float]` API; cleanup unconditionally calls `os.unlink`, so partial setup failures could raise in `finally`; stdout from the compiler is discarded and stderr is buffered until process end.
- Study notes: the protocol is mixed-mode I/O: JSON lines for event framing plus raw tensor bytes; understanding `log_reader.py` is necessary to interpret the stream correctly.
