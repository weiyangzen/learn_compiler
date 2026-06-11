# Research: sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/External.h

Source group: `group-005832-0e8a67dcc5e5`
Grouped report: `Docs/researches/groups/group-005832-0e8a67dcc5e5_research.md`

## `sources/llvm-project/clang/test/InstallAPI/Inputs/Simple/Simple.framework/Headers/External.h`
Purpose: InstallAPI fixture for interacting with externally defined ObjC types. Key symbols are subclass `ExternalManagedObject : NSManagedObject`, category `NSManagedObject (Simple)`, and `CoreDataGeneratedAccessors` methods on `ExternalManagedObject`; dependencies are `NSManagedObject` and `NSSet` from the Foundation stub. Study note: the file checks whether categories and subclass APIs on foreign types are surfaced correctly, including dynamically generated Core Data accessor patterns.
