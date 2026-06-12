# Research: sources/llvm-project/bolt/include/bolt/Profile/ProfileReaderBase.h

## Purpose
Defines the abstract interface implemented by all BOLT profile readers. It separates profile preprocessing, pre-CFG profile assignment, post-CFG profile assignment, source trust, and event metadata.

## Important APIs/Data Structures
`ProfileReaderBase` owns the profile filename and deletes copy/move operations. Virtual methods include `setBAT`, `preprocessProfile`, `readProfilePreCFG`, `readProfile`, `getReaderName`, `mayHaveProfileData`, `hasLocalsWithFileName`, `getEventNames`, and `isTrustedSource`.

## Control Flow
A concrete reader is constructed with a filename. BOLT first calls preprocessing when functions are discovered but not disassembled, may query `mayHaveProfileData()`, assigns profile in pre-CFG state when instruction addresses are available, then assigns remaining profile after CFG construction.

## Dependencies
Depends on LLVM `Error`, `StringSet`, and forward declarations for `BinaryContext`, `BinaryFunction`, and `BoltAddressTranslation`.

## Integration Points
Base class for `DataReader`, `DataAggregator`, YAML profile readers, and any future reader. It is the contract used by BOLT's profile-loading pipeline.

## Risks
Concrete readers must respect the phase contract: using CFG-only data in pre-CFG hooks or address-only data after maps are dropped can fail. `isTrustedSource()` influences how tolerant later consumers are of profile discrepancies.

## Test/Build Signals
Signals include successful polymorphic use through `ProfileReaderBase *`, correct reader names and filenames in diagnostics, and reader-specific behavior for BAT, event names, and trust flags.
