# The Simplex Algorithm

A written report on the **Simplex Algorithm** for linear programming, prepared for the
**Efficient Algorithms** module (M.Sc. Computer Science, SS 2026).

The report presents the algorithm from first principles: the geometry of linear programs,
a formal statement of the method, proofs of correctness and termination, a fully worked
tableau-by-tableau example, a discussion of complexity and practical behaviour, and the
duality theory that the algorithm yields as a by-product.

## Contents

| Section | Topic |
| --- | --- |
| Introduction | The LP problem, why simplex matters, geometric intuition, history |
| Preliminaries | Polyhedra, faces/vertices/basic solutions, LP standard forms |
| The Simplex Algorithm | Vertex-following idea, formal statement, pivot step, Bland's rule |
| Correctness and Termination | Invariants, weak duality, optimality/unboundedness, anti-cycling |
| A Worked Example | A small LP solved tableau by tableau |
| Complexity and Practical Behaviour | Klee–Minty worst case, average/smoothed analysis |
| Duality as a By-product | Duality Theorem and complementary slackness |
| Conclusion | Summary and outlook |

## Repository layout

```
.
├── report.tex        # Main LaTeX source
├── references.bib    # Bibliography (BibTeX)
├── Logo_FIM.png      # Faculty logo used on the title page
├── report.pdf        # Compiled report
└── Report_Template_for_Efficient_Algorithms/  # Original module template
```

## Building

The report is written in LaTeX and uses `natbib` for the bibliography. The simplest way
to build it is with `latexmk`:

```bash
latexmk -pdf report.tex
```

Or manually, to resolve citations and cross-references:

```bash
pdflatex report.tex
bibtex   report
pdflatex report.tex
pdflatex report.tex
```

### Requirements

A standard TeX distribution (e.g. [TeX Live](https://www.tug.org/texlive/) or
[MacTeX](https://www.tug.org/mactex/)) providing the following packages:
`fancyhdr`, `vmargin`, `babel`, `natbib`, `algorithm2e`, `hyperref`,
`amsmath`/`amsthm`/`amssymb`, `graphicx`, `booktabs`, `tikz`, `parskip`, `etoolbox`.

## Primary source

The report is based on the treatment of linear programming in
Bernhard Korte and Jens Vygen, *Combinatorial Optimization: Theory and Algorithms*,
5th ed., Springer, 2012. See [`references.bib`](references.bib) for the full bibliography.

## Author

**Azizbek Urmonov** — M.Sc. Computer Science
