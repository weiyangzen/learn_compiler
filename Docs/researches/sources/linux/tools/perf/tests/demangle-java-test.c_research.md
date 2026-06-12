# Research: sources/linux/tools/perf/tests/demangle-java-test.c

## Purpose
This test verifies Java symbol demangling through perf's symbol demangler.

## Important APIs and Data Structures
The test uses `dso__demangle_sym(NULL, 0, mangled)` and a table of Java-style mangled method signatures with expected readable names.

## Control flow
`test__demangle_java` iterates cases, demangles each string, logs missing or mismatched output, frees returned buffers, and returns failure if any demangled value differs.

## Dependencies
It depends on `symbol.h`, perf demangling logic, libc allocation, and perf test/debug helpers.

## Integration points
Registered as `DEFINE_SUITE("Demangle Java", demangle_java)` and included in generic perf tests.

## Risks
Cases cover representative signatures but not the entire JVM grammar. A null demangle result logs but does not set failure unless later mismatch handling catches it, so missing output handling should be reviewed carefully.

## Test and Build Signals
Runtime signal is `perf test "Demangle Java"` returning `Ok`.
