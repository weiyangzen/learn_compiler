# Research: sources/llvm-project/clang/test/Index/complete-super.cpp

Source group: `group-005829-6ad39068cf29`
Grouped report: `Docs/researches/groups/group-005829-6ad39068cf29_research.md`

## `sources/llvm-project/clang/test/Index/complete-super.cpp`
Purpose: completion around explicit base calls like `A::foo` and `A::bar`, plus access-specifier/inheritance keyword suggestions inside class definitions. Risk/study: it checks placeholder reuse from overriding method parameters and keyword-pattern formatting for `private:`, `protected:`, and `public:`.
