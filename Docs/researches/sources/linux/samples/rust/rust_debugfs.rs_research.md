# Research: sources/linux/samples/rust/rust_debugfs.rs

## Purpose
Show how a Rust platform driver can expose typed debugfs files.

## Important APIs/Data Structures
`RustDebugFs` owns a platform device reference, a debugfs `Dir`, and typed `File` handles for a `CString`, `Atomic<usize>`, `Mutex<Inner>`, fixed binary array, and vector blob. `Inner` implements `FromStr` for write parsing.

## Control Flow
The platform driver matches ACPI ID `LNUXBEEF`, probes, creates `sample_debugfs`, reads firmware `compatible`, creates debugfs files, and then mutates `counter` and `inner` in a pin-chain initializer.

## Dependencies
Requires Rust, `DEBUG_FS`, platform bus support, and ACPI firmware matching for the shown path.

## Integration Points
Connects platform-driver probing, firmware node property reads, debugfs typed file helpers, atomics, and mutex-backed values.

## Risks
Probe fails if the firmware node lacks required `compatible`. This is sample code with a fixed global debugfs directory name.

## Test/Build Signals
Builds with `CONFIG_SAMPLE_RUST_DEBUGFS`; runtime success is debugfs files under `sample_debugfs` and probe logs.
