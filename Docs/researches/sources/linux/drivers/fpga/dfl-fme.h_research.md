# Research: sources/linux/drivers/fpga/dfl-fme.h

## Purpose
- Defines private FME driver state and cross-file feature declarations for DFL FPGA Management Engine support.
- Serves as the internal contract among FME main, PR, error, and perf files.

## Important APIs/Data Structures
- `struct dfl_fme` stores the FME FPGA manager child and linked lists of FME FPGA regions and bridges.
- Extern declarations expose PR management, global error, and performance feature ops/id tables/groups to `dfl-fme-main.c`.

## Control Flow
- The header has no runtime control flow, but it defines the private state initialized by FME probe and populated by PR management init.
- FME subfeature registration in the main driver depends on the exported ops and id tables declared here.

## Dependencies
- Relies on platform-device and list-head types through including source files.
- Assumes DFL feature IDs and operation structures are provided by the DFL core.

## Integration Points
- Included by `dfl-fme-main.c`, `dfl-fme-pr.c`, `dfl-fme-error.c`, and `dfl-fme-perf.c`.
- Connects FME composite-object members listed in the Makefile.

## Risks
- Changes to `struct dfl_fme` affect PR child-device lifetime management and teardown.
- Missing extern declarations or mismatched composite objects create build-time symbol failures.

## Test/Build Signals
- Compile/link of `dfl-fme.o` validates declaration consistency.
- Runtime validation is indirect through FME probe, PR child creation, error sysfs, and perf PMU registration.
