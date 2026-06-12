# Research: sources/linux/tools/testing/selftests/tc-testing/TODO.txt

## Purpose
`TODO.txt` records known improvement areas for the tc-testing suite. It is not executable but documents design debt and desired framework capabilities.

## Important APIs/Data Structures
The file names conceptual components: feature detection, multiple `tc` versions, error handling, Python logging, result file output, plugin hooks, exception classes, `TestCase`, and `TestSuite`.

## Control Flow
There is no runtime control flow. The list describes future work that would affect how tdc discovers capabilities, reports output, invokes plugins, and models tests.

## Dependencies
The TODO items reference the Python tdc harness, plugin system, result reporting, and kernel/iproute2 feature availability.

## Integration Points
The text helps explain why existing plugin hooks are broad and why current errors/results may be less structured. It also aligns with `TdcPlugin.py` and `TdcResults.py`.

## Risks
Because this is aspirational, it can drift from implementation reality. It mentions partially complete work without exact state, so maintainers should verify current code before relying on it as a roadmap.

## Test/Build Signals
No direct build or test signal exists. Indirect signals are missing framework features or rough diagnostics during `tdc` runs.
