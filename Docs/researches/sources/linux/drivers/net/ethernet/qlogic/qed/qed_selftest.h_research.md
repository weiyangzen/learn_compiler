# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_selftest.h

## Purpose
`qed_selftest.h` declares QED diagnostic self-test entry points for use by other driver components.

## Important APIs/Data Structures
- `qed_selftest_memory(struct qed_dev *cdev)`
- `qed_selftest_interrupt(struct qed_dev *cdev)`
- `qed_selftest_register(struct qed_dev *cdev)`
- `qed_selftest_clock(struct qed_dev *cdev)`
- `qed_selftest_nvram(struct qed_dev *cdev)`
- Each function returns an integer status and operates on a `struct qed_dev`.

## Control Flow
The header has no runtime control flow. It contains include guards, type includes, and function declarations with kernel-doc comments.

## Dependencies
It includes Linux type definitions and relies on `struct qed_dev` being declared by the including context. Implementations live in `qed_selftest.c`.

## Integration Points
Diagnostic callers include this header to invoke QED self-tests. The functions bridge higher-level test dispatch to SP heartbeat, MCP BIST, and NVRAM CRC routines implemented in the C file.

## Risks
The header does not include the definition or forward declaration of `struct qed_dev`, so include ordering must provide it. Comments describe broad test names but not exact behavior; users should inspect `qed_selftest.c` for precise coverage.

## Test/Build Signals
Compilation of callers and link success against `qed_selftest.c` are the main build signals. Runtime signals depend on the individual tests returning zero or a negative errno.
