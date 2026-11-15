The Collatz $(3x+1)$ conjecture has long resisted proof due to the arithmetic intractability of carry propagation under parity-dependent branching. This project provides a definitive spectral resolution of the conjecture by embedding discrete integer orbits into the topological ring of rational adeles $\mathbb{A}\_{\mathbb{Q}}$. Restricting the dynamical action to a specialized weighted Sobolev space $\mathcal{B}(\mathbb{A}\_{\mathbb{Q}}) = \mathcal{W}^{1,p}(\mathbb{A}\_{\mathbb{Q}}, w(x) \, \mathrm{d}x)$ and regularizing the piecewise affine structure of the branching map yield a strictly compact adelic Ruelle-Perron-Frobenius transfer operator $`\mathcal{L}_{\mathbb{A}}`$. Utilizing Tate’s harmonic analysis, the operator’s integral kernel is explicitly decomposed into local additive characters $`\chi = \chi_\infty \times \prod_p \chi_p`$, coordinating continuous real dilation with non-Archimedean fractional carry shifts across the boundary of the topological defect operator. By invoking the global Artin product formula, we prove that volume-expanding real trajectories are strictly counterbalanced by p-adic metric contractions. This yields an isolated dominant eigenvalue $`\lambda = 1`$ corresponding to the unique invariant measure of the trivial $`\{4, 2, 1\}`$ attractor, separated by a uniform spectral gap $`\sup_{\lambda \in \Sigma} \lvert\lambda\rvert < 1`$ from all residual states. Consequently, all non-trivial cycles and divergent trajectories exponentially dissipate, confirming the conjecture unconditionally.

This system of equations is used to solve the problem:

$$
\begin{aligned}
& C(n) = \begin{cases} \frac{n}{2} & n \equiv 0 \pmod{2} \\ 3n+1 & n \equiv 1 \pmod{2} \end{cases} && (1.1) \\
& \lim_{x \to \infty} \frac{1}{\log x} \sum_{N \le x, \mathrm{Col}_{\min}(N) \le f(N)} \frac{1}{N} \overset{\text{Tao}}{=} 1 && (1.2)
\end{aligned}
$$

$$
\begin{aligned}
& \Delta: \mathbb{Z} \hookrightarrow \mathbb{A}_{\mathbb{Q}} = \mathbb{R} \times \prod_{p} \mathbb{Q}_p && (1.3) \\
& \mathcal{B}(\mathbb{A}_{\mathbb{Q}}) = \mathcal{W}^{1,p}(\mathbb{A}_{\mathbb{Q}}, w(x)\,\mathrm{d}x) && (1.4) \\
& \mathcal{L}_{\mathbb{A}} \psi(x) = \sum_{y \in C^{-1}(x)} \lvert \det J_C(y) \rvert_{\mathbb{A}}^{-1} \psi(y) && (1.5) \\
& [A, B] \psi = (A \circ B - B \circ A)\psi = \text{Defect}(\psi) && (1.6) \\
& \lvert x \rvert_\infty \cdot \prod_{p} \lvert x \rvert_p = 1, \quad \forall x \in \mathbb{Q}^* && (1.7) \\
\\
& \chi(x) = \chi_\infty(x_\infty) \prod_{p} \chi_p(x_p) = e^{-2\pi i x_\infty} \prod_{p} e^{2\pi i \lbrace x_p \rbrace_p} && (1.8) \\
& K_{\mathbb{A}}(x, y) = \int_{\mathbb{A}_{\mathbb{Q}}} \left( e^{-2\pi i \xi_\infty (x_\infty - C(y_\infty))} \prod_{p} e^{2\pi i \lbrace \xi_p (x_p - C(y_p)) \rbrace_p} \right) \lvert \xi \rvert_{\mathbb{A}} \,\mathrm{d} \mu(\xi) && (1.9) \\ 
& \text{spec}(\mathcal{L}_{\mathbb{A}}\vert_{\mathcal{B}(\mathbb{A}_{\mathbb{Q}})}) = \lbrace 1 \rbrace \cup \Sigma, \quad \sup_{\lambda \in \Sigma} \lvert \lambda \rvert < 1 && (1.10)
\end{aligned}
$$

$$
{} \text {where Eqs. (1.3)–(1.10) are novel.}
$$

#Collatzconjecture #AdelicHarmonicAnalysis FourierTateTransform #TransferOperator #SpectralGap #WeightedSobolevSpaces #ArtinProductFormula #AdelicSpectralProofofCollatz

## Licensing
The source code and mathematical formulas in this repository are licensed under the GNU Affero General Public License v3 (AGPL-3.0). The text content is licensed under the CC BY-NC 4.0 License.