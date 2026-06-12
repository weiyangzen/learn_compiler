# Research: sources/llvm-project/lldb/test/API/functionalities/tail_call_frames/cross_dso/Makefile

## Purpose
Build recipe for the `tail_call_frames / cross_dso` LLDB API test fixture. It tells the lldbsuite make harness which sources, libraries, and generated artifacts are needed for this scenario.

## Important APIs/Data Structures
- Build variables/rules: `LD_EXTRAS := -L. -l$(LIB_PREFIX)One -l$(LIB_PREFIX)Two`, `C_SOURCES := main.c`, `CFLAGS_EXTRAS := -O2`, `include Makefile.rules`, `"$(MAKE)" VPATH=$(SRCDIR)/$* -I $(SRCDIR) -f $(SRCDIR)/$*.mk DSYMUTIL=$(DSYMUTIL)`

## Control Flow
- The test harness invokes this makefile, expands source and linker variables, builds any dynamic libraries or executables, then hands the artifacts to the Python test.

## Dependencies
- Includes `Makefile.rules`, the external lldbsuite build harness file referenced by this makefile but not inspected here.
- Uses `C_SOURCES` to declare build inputs or options.
- Uses `LD_EXTRAS` to declare build inputs or options.

## Integration Points
- Discovered by lldbsuite when the corresponding Python API test calls `self.build()` or otherwise requests fixture construction.

## Risks
- Build variable changes can silently alter which fixture code is tested.
- Shared-library rules are sensitive to platform library naming and loader behavior.

## Test and Build Signals
- Successful build of declared objects/libraries/executables is the direct signal; the paired Python test supplies behavioral assertions.
