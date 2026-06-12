# Research: sources/linux/arch/mips/bmips/Kconfig

## Purpose
Declares build-time configuration symbols for this MIPS platform subtree, notably `DT_NONE`, `DT_BCM93384WVG`, `DT_BCM93384WVG_VIPER`, `DT_BCM96368MVWG`, `DT_BCM9EJTAGPRB`, `DT_BCM97125CBMB`, `DT_BCM97346DBSMB`, `DT_BCM97358SVMB`.

## Important APIs/Data Structures
- Config symbols: `DT_NONE`, `DT_BCM93384WVG`, `DT_BCM93384WVG_VIPER`, `DT_BCM96368MVWG`, `DT_BCM9EJTAGPRB`, `DT_BCM97125CBMB`, `DT_BCM97346DBSMB`, `DT_BCM97358SVMB`, `DT_BCM97360SVMB`, `DT_BCM97362SVMB`

## Control Flow
Control flow is build-time only: the file declares symbols `DT_NONE`, `DT_BCM93384WVG`, `DT_BCM93384WVG_VIPER`, `DT_BCM96368MVWG`, `DT_BCM9EJTAGPRB`, `DT_BCM97125CBMB`, `DT_BCM97346DBSMB`, `DT_BCM97358SVMB`; pulls dependent symbols such as `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`.

## Dependencies
- Selected Kconfig dependencies: `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`, `BUILTIN_DTB`

## Integration Points
Feeds symbol selection for sibling source files rather than runtime call chains.

## Risks
- Wrong symbol selection can build an image with mismatched CPU, board, or feature assumptions that only fail at boot.

## Test/Build Signals
- Build signal: enabling the declared symbols changes object coverage or CPU/board capability selection during configuration.
