# Research: sources/llvm-project/clang/test/Modules/Inputs/PR21547/FirstHeader.h

Source group: `group-005837-b2d8e800bf38`
Grouped report: `Docs/researches/groups/group-005837-b2d8e800bf38_research.md`

## `sources/llvm-project/clang/test/Modules/Inputs/PR21547/FirstHeader.h`
Template matrix fixture: `TMatrixT`, typedef `TMatrixD`, conversion ctor, destructor, `Determinant` calling `f(*this)`, and explicit instantiations for `float/double`. Role is template instantiation/ODR merge regression. Risk/study: out-of-class use through typedef is important.
