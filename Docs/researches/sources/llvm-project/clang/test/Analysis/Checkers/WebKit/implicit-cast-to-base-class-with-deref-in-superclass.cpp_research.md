# Research: sources/llvm-project/clang/test/Analysis/Checkers/WebKit/implicit-cast-to-base-class-with-deref-in-superclass.cpp

Source group: `group-005034-1e2ff6045271`
Grouped report: `Docs/researches/groups/group-005034-1e2ff6045271_research.md`

## `sources/llvm-project/clang/test/Analysis/Checkers/WebKit/implicit-cast-to-base-class-with-deref-in-superclass.cpp`
Purpose: negative test for passing a `Ref<SubEvent>` into a `Base&` parameter through inheritance.  
Key symbols/deps: `Base::ref/deref`, `Event`, `SubEvent::create`, `someFunction(Base&)`; integration role is ensuring implicit upcast plus `Ref` conversion is recognized as protected.
