# Research: sources/linux/arch/s390/crypto/Makefile

## Purpose
This Makefile maps s390 crypto configuration symbols to object files. It is the build-time switchboard that decides which accelerated or support modules from this subset become part of the kernel or as loadable modules.

## Important APIs/Data Structures
The key build interfaces are the obj-$(CONFIG_...) assignments for aes_s390.o, paes_s390.o, prng.o, hmac_s390.o, and phmac_s390.o, plus the unconditional obj-y inclusion of arch_random.o. There are no runtime data structures; the outputs are object-selection rules.

## Control Flow
At build time, Kconfig results expand the obj- assignments and determine which sources are compiled. arch_random.o is always built into the architecture because it supplies shared symbols regardless of whether optional crypto drivers are enabled.

## Dependencies
It depends on the matching Kconfig symbols existing somewhere in the configuration tree and on the implementation files exporting sensible init and exit paths for the selected linkage mode.

## Integration Points
This file ties the configuration layer to the crypto implementation subset. Reviewing module reachability for aes_s390.c, paes_s390.c, hmac_s390.c, phmac_s390.c, prng.c, and arch_random.c starts here.

## Risks
Build-system drift is the main risk: object names, config symbols, and source files must stay synchronized. Another subtlety is that arch_random.o is unconditional, so reviewers should not assume it follows the optional crypto menu gating.

## Test/Build Signals
The build output itself is the signal: selected objects appear in the arch/s390/crypto build, and arch_random.o always does. Link failures or missing module aliases usually trace back to mismatches exposed by this file.
